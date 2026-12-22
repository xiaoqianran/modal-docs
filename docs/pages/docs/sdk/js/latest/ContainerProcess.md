# ContainerProcess

```typescript
class ContainerProcess {
  stdin: ModalWriteStream<R>;
  stdout: ExecOutputStream<R>;
  stderr: ExecOutputStream<R>;
  get processId(): string; // Process ID to pass to `sandbox.processes.get(processId)`. This is not the process's PID in the guest OS.
}
```

## wait

```typescript
async wait(): Promise<number>
```

Wait for process completion and return the exit code.
