# SandboxStatus

A snapshot of a `Sandbox`'s lifecycle, returned by `Sandbox.status()`.

Prefer the predicates `isRunning` and `terminatedWithError` for lifecycle decisions: their
meaning stays the same as new states and termination reasons are added.

To check for a specific state or termination reason, compare `state` or `terminationReason`,
e.g. `status.terminationReason === "preempted"`. These hold the closest value this version of
the SDK recognizes.

`stateName` and `terminationReasonName` hold the values as reported, which may be newer than
this SDK. Use them for display and logging.

`since` is when the Sandbox entered its current state, e.g. when it became ready or when it
terminated. `deadline` is set only while the Sandbox is terminating: it's when the Sandbox will
be killed if it hasn't exited by then.

```typescript
interface SandboxStatus {
  state: SandboxState;
  /**
   * The state as reported, e.g. `"ready"`. Use `state` for lifecycle decisions so your application
   * doesn't break when the server reports newer states than this SDK. Use `stateName` for display
   * and logging.
   */
  stateName: string;
  /**
   * Why the Sandbox is terminating or terminated, or `"unknown"` if no reason was reported.
   * Undefined in other states.
   */
  terminationReason?: SandboxTerminationReason;
  /**
   * The reason as reported, e.g. `"timeout"`. Use `terminationReason` for lifecycle decisions so
   * your application doesn't break when the server reports newer reasons than this SDK. Use
   * `terminationReasonName` for display and logging.
   */
  terminationReasonName?: string;
  /** The process's exit code, or undefined if it isn't known. */
  exitCode?: number;
  /** Human-readable detail. */
  message?: string;
  /** When the Sandbox entered its current state. */
  since: Date;
  /**
   * When the Sandbox will be killed if it hasn't exited by then. Set only while the Sandbox is
   * terminating, and undefined otherwise.
   */
  deadline?: Date;
  /** The Sandbox's process is executing, including while terminating. */
  isRunning: boolean;
  /**
   * Once terminated: whether the Sandbox ended in error, e.g. because it exited with a non-zero
   * code or hit its timeout. Terminating it via the API or hitting its idle timeout is not an error.
   */
  terminatedWithError?: boolean;
}
```
