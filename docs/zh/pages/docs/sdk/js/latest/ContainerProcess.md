<!-- modal-docs: machine-translated zh-CN from English source -->

# 容器进程

```typescript
class ContainerProcess {
  stdin: ModalWriteStream<R>;
  stdout: ExecOutputStream<R>;
  stderr: ExecOutputStream<R>;
  get processId(): string; // Process ID to pass to `sandbox.processes.get(processId)`. This is not the process's PID in the guest OS.
}
```

## 等待

```typescript
async wait(): Promise<number>
```

等待进程完成并返回退出代码。