<!-- modal-docs: machine-translated zh-CN from English source -->

# 执行输出流

带有字节检查点的管道执行输出流。

```typescript
interface ExecOutputStream<R> extends ModalReadStream<R> {
  /** Return the current byte position. */
  tell(): number;
  /**
   * Move to a byte offset. You can seek after the stream has ended, but reading
   * after that seek throws `InvalidError`. Do not seek while a read is in
   * progress. In text mode, seek to the start of a UTF-8 character.
   */
  seek(offset: number): void;
}
```