# Meteor Issue #13490 — Zombie Server Processes on Dev Restart

## Summary

Registering a `SIGTERM` process event listener in a Meteor application prevents the
development server from shutting down child processes between hot-code restarts. This
results in multiple server instances (zombie processes) running simultaneously.

This document describes the root cause, the exact code change that resolves the issue,
and the test results confirming the fix.

## Affected Component

- **File:** `~/.meteor/packages/meteor-tool/<version>/mt-os.linux.x86_64/tools/runners/run-app.js`
- **Method:** `AppProcess.prototype.stop`
- **Tested on:** Meteor 3.4.0, Linux x86_64

## Reproducing the Issue

Add the following to `server/main.js`:

```javascript
import { Random } from "meteor/random";

const id = Math.random().toFixed(4);
let count = 0;

Meteor.setInterval(() => {
    console.log(`Instance #${id} | Ticks: ${count++}`);
}, 1000);

Meteor.startup(() => {
    process.on('SIGTERM', () => {
        console.log(`Instance #${id} should be shutting down now`);
    });
});
```

Steps:

1. Run the application with `meteor run`.
2. Observe the periodic tick logs in the terminal.
3. Make any change to `server/main.js` to trigger a server restart.
4. Observe that the old instance continues to print ticks alongside the new instance.

## Root Cause

### Signal handling in Node.js

When a Node.js process registers a listener for `SIGTERM` via `process.on('SIGTERM', handler)`,
the default signal disposition (process termination) is replaced by the user-provided handler.
If the handler does not explicitly call `process.exit()`, the process survives the signal.

### The original `stop` method

The `AppProcess.prototype.stop` method in `run-app.js` was implemented as follows:

```javascript
stop: function () {
    var self = this;
    if (self.proc && self.proc.pid) {
      self.proc.removeAllListeners('close');
      self.proc.removeAllListeners('error');
      self.proc.kill();
    }
    self.proc = null;
    self.onListen = null;
    self.onExit = null;
},
```

There are three problems with this implementation:

1. **`self.proc.kill()` sends `SIGTERM` by default.** If user code has registered a
   `SIGTERM` handler that does not call `process.exit()`, the child process stays alive.

2. **The method is synchronous and does not wait for the child to terminate.** It sends
   the signal and immediately sets `self.proc = null`, discarding any reference to the
   child process. The caller has no way to know whether the child actually exited.

3. **Event listeners are removed before the kill.** `removeAllListeners('close')` and
   `removeAllListeners('error')` are called before `kill()`, so the parent never
   observes a failure to terminate.

### Why `METEOR_PARENT_PID` does not help

Meteor sets a `METEOR_PARENT_PID` environment variable and the child process periodically
checks whether the parent is still alive (in `boot.js`). However, during a normal
development restart, the parent Meteor tool process is still running. The zombie children
pass this liveness check indefinitely.

## The Fix

### Patch applied to `run-app.js`

The `stop` method is replaced with an `async` implementation that sends `SIGTERM`, waits
up to 2 seconds for the process to exit, and then escalates to `SIGKILL`.

This approach is consistent with the existing kill strategy used in `run-mongo.js` within
the same codebase, where MongoDB is terminated using a `SIGINT` followed by a `SIGKILL`
escalation after a timeout.

#### Original code

```javascript
  // Idempotent. Once stop() returns it is guaranteed that you will
  // receive no more callbacks from this AppProcess.
  stop: function () {
    var self = this;
    if (self.proc && self.proc.pid) {
      self.proc.removeAllListeners('close');
      self.proc.removeAllListeners('error');
      self.proc.kill();
    }
    self.proc = null;
    self.onListen = null;
    self.onExit = null;
  },
```

#### Patched code

```javascript
  // Idempotent. Once stop() returns it is guaranteed that you will
  // receive no more callbacks from this AppProcess.
  stop: async function () {
    var self = this;
    if (self.proc && self.proc.pid) {
      var pid = self.proc.pid;
      self.proc.removeAllListeners('close');
      self.proc.removeAllListeners('error');
      self.proc.kill(); // SIGTERM for graceful shutdown

      // Wait up to 2 seconds for the process to exit, then escalate to SIGKILL.
      // This prevents zombie processes when user code registers a SIGTERM handler
      // without calling process.exit(). See: https://github.com/meteor/meteor/issues/13490
      for (var i = 0; i < 20; i++) {
        await new Promise(function (resolve) { setTimeout(resolve, 100); });
        try {
          process.kill(pid, 0); // Check if process is still alive
        } catch (e) {
          // Process is dead, we're done
          break;
        }
        if (i === 19) {
          // Process didn't exit after 2s, force kill
          try { process.kill(pid, 'SIGKILL'); } catch (e) { /* already dead */ }
        }
      }
    }
    self.proc = null;
    self.onListen = null;
    self.onExit = null;
  },
```

### How it works

1. The PID is captured from `self.proc.pid` before any cleanup.
2. `SIGTERM` is sent via `self.proc.kill()`, giving the child process a chance to
   shut down gracefully.
3. A polling loop runs every 100ms for up to 20 iterations (2 seconds total).
   Each iteration sends signal `0` to the PID, which does not deliver a signal but
   checks whether the process exists. If the check throws, the process has exited.
4. If the process is still alive after 20 iterations, `SIGKILL` is sent. This signal
   cannot be caught, blocked, or ignored, guaranteeing termination.
5. `self.proc`, `self.onListen`, and `self.onExit` are nullified after the process
   is confirmed dead or forcefully killed.

### Compatibility notes

- The `stop` method was already called with `await` at the call site (line 868 of
  `run-app.js`), so changing it from synchronous to `async` does not require any
  modifications to the caller.
- The 2-second grace period is consistent with the timeout used in `run-mongo.js`
  for the same purpose.

## Test Results

After applying the patch, the reproduction scenario was re-executed without modifying
the user application code (the `SIGTERM` handler still does not call `process.exit()`).

![Terminal output after applying the fix](./assets/no_zombies.png)

Observed behavior:

1. The old instance (`#0.4462`) was running and printing ticks (19, 20, ...).
2. A file change triggered a server restart. Rspack recompiled the server bundle.
3. The old instance received `SIGTERM` and printed its shutdown message.
4. The old instance continued for approximately 2 more ticks during the grace period.
5. After the 2-second timeout, `SIGKILL` terminated the old instance.
6. The new instance (`#____`) started at tick 0 and was the only instance running.

No zombie processes were observed.

## User-Side Workaround

For users who cannot patch the Meteor tool, the `SIGTERM` handler should explicitly
call `process.exit()`:

```javascript
Meteor.startup(() => {
    process.on('SIGTERM', () => {
        // Perform cleanup (close database connections, flush logs, etc.)
        process.exit(0);
    });
});
```

## References

- [Meteor Issue #13490](https://github.com/meteor/meteor/issues/13490)
- [Node.js `ChildProcess.kill()` documentation](https://nodejs.org/api/child_process.html#subprocesskillsignal)
- [Node.js signal events documentation](https://nodejs.org/api/process.html#signal-events)
- Source: `~/.meteor/packages/meteor-tool/3.4.0/mt-os.linux.x86_64/tools/runners/run-app.js`
- Precedent: `~/.meteor/packages/meteor-tool/3.4.0/mt-os.linux.x86_64/tools/runners/run-mongo.js` (lines 310-330)
