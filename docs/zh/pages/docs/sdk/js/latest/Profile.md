<!-- modal-docs: machine-translated zh-CN from English source -->

# 简介

从 `Config` 解析配置对象和环境变量。

```typescript
interface Profile {
  serverUrl: string;
  tokenId?: string;
  tokenSecret?: string;
  accessToken?: string;
  oauthRefreshToken?: string;
  oauthClientId?: string;
  oauthJwtKey?: string;
  /** oidcTokenFile and oidcTrustId must be set together. */
  oidcTokenFile?: string;
  oidcTrustId?: string;
  environment?: string;
  imageBuilderVersion?: string;
  logLevel?: string;
  extraCACertFile?: string;
  extraCACertDir?: string;
  /** Parsed from MODAL_MAX_THROTTLE_WAIT. null means unlimited. */
  maxThrottleWaitSecs?: number;
  /**
   * How long a Sandbox connection may sit idle before the client gives it up.
   * The Sandbox stays usable: the next operation reconnects. Zero keeps
   * connections open until the client closes.
   */
  sandboxChannelIdleTimeoutMs: number;
  /**
   * Set by the MODAL_SANDBOX_V2 environment variable or the sandbox_v2
   * profile key in .modal.toml. Defaults to true when neither is set.
   */
  sandboxV2: boolean;
  /**
   * Whether a paused persistent Sandbox has to be resumed explicitly. When
   * true, an operation that needs a running session throws SandboxPaused.
   * When false, the Sandbox resumes on its own. Set by the
   * MODAL_SANDBOX_EXPLICIT_RESUME environment variable or the
   * sandbox_explicit_resume profile key in .modal.toml. Defaults to false.
   */
  sandboxExplicitResume: boolean;
}
```