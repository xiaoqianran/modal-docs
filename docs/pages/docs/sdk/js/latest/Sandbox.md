# Sandbox

Sandboxes are secure, isolated containers in Modal that boot in seconds.

```typescript
class Sandbox {
  readonly sandboxId: string;
  get stdin(): ModalWriteStream<string>;
  get stdout(): ModalReadStream<string>;
  get stderr(): ModalReadStream<string>;
  get logs(): SandboxLogsManager; // Access persisted entrypoint logs emitted by this Sandbox. Use `fetch()` to read logs from a UTC time range and `tail()` to read the most recent logs. This is separate from `stdout` and `stderr`, which expose the Sandbox's live output streams.
  get events(): SandboxEvents; // Namespace for fetching exec, TCP, and HTTP activity in a Sandbox.
  get filesystem(): SandboxFilesystem;
  get experimentalSidecars(): SidecarService; // Operations for managing sidecar containers that run alongside the Sandbox's main container. EXPERIMENTAL: the API is subject to change.
  get processes(): ProcessService; // Access processes started with `Sandbox.exec`.
}
```

## create

*Accessed via `modal.sandboxes`*

```typescript
async create(
  app: App,
  image: Image,
  params: SandboxCreateParams = {},
): Promise<Sandbox>
```

Create a new `Sandbox` in the `App` with the specified `Image` and options.

**Parameters** (`SandboxCreateParams`)

Optional parameters for `client.sandboxes.create()`.

* `cpu?` (`number`): Reservation of physical CPU cores for the Sandbox, can be fractional. Modal Sandboxes support bursting above the CPU request, so most users don't need to specify a request.
* `cpuLimit?` (`number`): Hard limit of physical CPU cores for the Sandbox, can be fractional.
* `memoryMiB?` (`number`): Reservation of memory in MiB. Modal Sandboxes support bursting above the memory request, so most users don't need to specify a request.
* `memoryLimitMiB?` (`number`): Hard limit of memory in MiB.
* `runtime?` (`SandboxRuntime`): Runtime under which the Sandbox executes, or undefined to let Modal pick.
* `gpu?` (`string | string[]`): GPU reservation for the Sandbox (e.g. "A100", "T4:2", "A100-80GB:4"), or a list of them in order of preference.
* `timeoutMs?` (`number`): Maximum lifetime of the Sandbox in milliseconds. Defaults to 5 minutes.
* `idleTimeoutMs?` (`number`): The amount of time in milliseconds that a Sandbox can be idle before being terminated.
* `workdir?` (`string`): Working directory of the Sandbox.
* `command?` (`string[]`): Sequence of program arguments for the main process. Default behavior is to sleep indefinitely until timeout or termination.
* `env?` (`Record<string, string>`): Environment variables to set in the Sandbox.
* `secrets?` (`Secret[]`): `Secret`s to inject into the Sandbox as environment variables.
* `volumes?` (`Record<string, Volume>`): Mount points for Modal `Volume`s.
* `cloudBucketMounts?` (`Record<string, CloudBucketMount>`): Mount points for `CloudBucketMount`s.
* `pty?` (`boolean`): Enable a PTY for the Sandbox entrypoint command. When enabled, all output (stdout and stderr from the process) is multiplexed into stdout, and the stderr stream is effectively empty.
* `encryptedPorts?` (`number[]`): List of ports to tunnel into the Sandbox. Encrypted ports are tunneled with TLS.
* `h2Ports?` (`number[]`): List of encrypted ports to tunnel into the Sandbox, using HTTP/2.
* `unencryptedPorts?` (`number[]`): List of ports to tunnel into the Sandbox without encryption.
* `blockNetwork?` (`boolean`): Whether to block all network access from the Sandbox.
* `outboundCidrAllowlist?` (`string[]`): List of CIDRs the Sandbox is allowed to access. If not set, all CIDRs are allowed. Cannot be used with blockNetwork.
* `outboundDomainAllowlist?` (`string[]`): List of domain names the Sandbox is allowed to access. Supports wildcard prefixes (`*.example.com`). Cannot be used with blockNetwork.
* `experimentalOutboundPolicy?` (`ExperimentalOutboundPolicy`): Configuration for replacing headers in outbound HTTPS requests from the Sandbox. Secrets referenced by the policy are resolved outside the Sandbox and are never visible to the workload. See `ExperimentalOutboundPolicy`.
* `outboundPolicy?` (`OutboundPolicy`): Ordered routing rules for the Sandbox's outbound traffic. See `OutboundPolicy`. Cannot be used with blockNetwork, outboundCidrAllowlist, outboundDomainAllowlist or experimentalOutboundPolicy. Can be replaced later with `Sandbox.setOutboundPolicy()`.
* `inboundCidrAllowlist?` (`string[]`): List of CIDRs allowed to connect inbound to the Sandbox (encrypted tunnels and connection tokens). If not set, all IPs are allowed. Cannot be used with blockNetwork.
* `i6pn?` (`boolean`): Enable private IPv6 networking (i6pn) so Sandboxes in the same workspace can address each other directly at their `i6pn.modal.local` address. Pin every Sandbox in the group to the same specific region (e.g. `regions: ["us-east-1"]`). Cannot be used with blockNetwork.
* `cloud?` (`string`): Cloud provider to run the Sandbox on.
* `regions?` (`string[]`): Region(s) to run the Sandbox on.
* `verbose?` (`boolean`): Enable verbose logging.
* `proxy?` (`Proxy`): Reference to a Modal `Proxy` to use in front of this Sandbox.
* `readinessProbe?` (`Probe`): Probe used to determine when the Sandbox is ready. If not configured, the Sandbox is ready when it starts.
* `name?` (`string`): Optional name for the Sandbox. Unique within an App.
* `tags?` (`Record<string, string>`): Tags to attach to the Sandbox. Filterable via `client.sandboxes.list`.
* `experimentalOptions?` (`Record<string, any>`): Optional experimental options.
* `customDomain?` (`string`): If set, connections to this Sandbox will be subdomains of this domain rather than the default. This requires prior manual setup by Modal and is only available for Enterprise customers.
* `includeOidcIdentityToken?` (`boolean`): If true, the sandbox will receive a MODAL\_IDENTITY\_TOKEN env var for OIDC-based auth (e.g. to AWS, GCP).
* `experimentalEnableSnapshot?` (`boolean`): Enable memory snapshots.
* `experimentalPersistent?` (`boolean`)

## fromId

*Accessed via `modal.sandboxes`*

```typescript
async fromId(sandboxId: string): Promise<Sandbox>
```

Constructs a `Sandbox` handle from a Sandbox ID of a previously created
Sandbox, as retrieved by `sandbox.sandboxId`.

**Returns:** Sandbox with ID

## fromName

*Accessed via `modal.sandboxes`*

```typescript
async fromName(
  appName: string,
  name: string,
  params?: SandboxFromNameParams,
): Promise<Sandbox>
```

Get a running `Sandbox` by name from a deployed `App`.

Raises a `NotFoundError` if no running Sandbox is found with the given name.
If `includeTerminated` is set to `true` and no Sandbox with the name is currently
running, the most recent terminated Sandbox will be returned instead.
A Sandbox's name is the `name` argument passed to `sandboxes.create()`.

* `appName`: Name of the deployed App
* `name`: Name of the Sandbox

**Parameters** (`SandboxFromNameParams`)

Optional parameters for `client.sandboxes.fromName()`.

* `environment?` (`string`)
* `includeTerminated?` (`boolean`): If `includeTerminated` is set to `true` and no Sandbox with the name is currently running, the most recent terminated Sandbox will be returned instead.

**Returns:** Promise that resolves to a Sandbox

## experimentalFromSnapshot

*Accessed via `modal.sandboxes`*

```typescript
async experimentalFromSnapshot(
  snapshot: SandboxSnapshot,
  params?: SandboxExperimentalFromSnapshotParams,
): Promise<Sandbox>
```

Restore a `Sandbox` from a memory snapshot.

The restore targets the same backend the snapshot was taken from. A V1
snapshot restores as a V1 sandbox, a V2 snapshot as a V2 sandbox.

EXPERIMENTAL: the API is subject to change.

**Parameters** (`SandboxExperimentalFromSnapshotParams`)

Optional parameters for `client.sandboxes.experimentalFromSnapshot()`.

* `name?` (`string | null`): Name for the restored Sandbox. Omit to reuse the original Sandbox's name, pass `null` to leave it unnamed, or pass a string to override it.

## list

*Accessed via `modal.sandboxes`*

```typescript
async *list(
  params: SandboxListParams = {},
): AsyncGenerator<Sandbox, void, unknown>
```

List all `Sandbox`es for the current Environment or App ID (if specified).
If tags are specified, only Sandboxes that have at least those tags are returned.

**Parameters** (`SandboxListParams`)

Optional parameters for `client.sandboxes.list()`.

* `appId?` (`string`): Filter Sandboxes for a specific `App`.
* `tags?` (`Record<string, string>`): Only return Sandboxes that include all specified tags.
* `environment?` (`string`): Override environment for the request; defaults to current profile.

## createConnectToken

```typescript
async createConnectToken(
  params?: SandboxCreateConnectTokenParams,
): Promise<SandboxCreateConnectCredentials>
```

Create a token for making HTTP connections to the Sandbox.

**Parameters** (`SandboxCreateConnectTokenParams`)

Optional parameters for `Sandbox.createConnectToken()`.

* `userMetadata?` (`string`): Optional user-provided metadata string that will be added to the headers by the proxy when forwarding requests to the Sandbox.
* `port?` (`number`): Container port that requests are routed to when using this token. Defaults to 8080.

## detach

```typescript
detach(): void
```

Disconnect from the Sandbox, cleaning up local resources.
The Sandbox continues running on Modal's infrastructure.
After calling detach(), most operations on this Sandbox object will throw.

This does not block on or interrupt ongoing reads or calls. Connection
resources are closed promptly once those operations finish.

## exec

```typescript
async exec(
  command: string[],
  params?: SandboxExecParams & { mode?: "text" },
): Promise<ContainerProcess<string>>
async exec(
  command: string[],
  params: SandboxExecParams & { mode: "binary" },
): Promise<ContainerProcess<Uint8Array>>
```

**Parameters** (`SandboxExecParams`)

Optional parameters for `Sandbox.exec()`.

* `mode?` (`StreamMode`): Specifies text or binary encoding for input and output streams.
* `stdout?` (`StdioBehavior`): Whether to pipe or ignore standard output.
* `stderr?` (`StdioBehavior`): Whether to pipe or ignore standard error.
* `workdir?` (`string`): Working directory to run the command in.
* `timeoutMs?` (`number`): Timeout for the process in milliseconds. Defaults to 0 (no timeout).
* `env?` (`Record<string, string>`): Environment variables to set for the command.
* `secrets?` (`Secret[]`): `Secret`s to inject as environment variables for the commmand.
* `pty?` (`boolean`): Enable a PTY for the command. When enabled, all output (stdout and stderr from the process) is multiplexed into stdout, and the stderr stream is effectively empty.

## experimentalGetExitSnapshot

```typescript
async experimentalGetExitSnapshot(
  params?: SandboxExperimentalGetExitSnapshotParams,
): Promise<Image>
```

Get the exit filesystem snapshot image.

An exit snapshot captures the Sandbox filesystem when the Sandbox exits,
whether its entrypoint finishes gracefully, abruptly, or it is stopped with
`Sandbox.terminate`. The resulting `Image` can be passed to
`client.sandboxes.create()` to start a new
Sandbox from the saved filesystem.

Exit snapshots are opt-in: the Sandbox must have been created with
`experimentalOptions: { enable_exit_snapshot: true }`. Calling this on a
Sandbox created without that option throws an `InvalidError`.

**Parameters** (`SandboxExperimentalGetExitSnapshotParams`)

Optional parameters for Sandbox.experimentalGetExitSnapshot().

* `timeoutMs?` (`number`): Total time to wait in milliseconds, spread across repeated long polls of at most `EXIT_SNAPSHOT_LONG_POLL_TIMEOUT` seconds each. `undefined` (the default) waits until the snapshot reaches a terminal state. `0` performs an immediate check without waiting.

**Returns:** The exit snapshot Image.

**Raises:**

* `InvalidError`: If `timeoutMs` is negative, or if exit snapshots were not enabled when the Sandbox was created.
* `TimeoutError`: If `timeoutMs` elapses before the snapshot reaches a terminal state. This includes `timeoutMs = 0` when the snapshot is still pending.
* `SnapshotCreationError`: Snapshot operation is done and failed. Polling again will not produce an Image; filesystem state is gone.
* `NotFoundError`: If the Sandbox does not exist.

```ts
const sb = await modal.sandboxes.create(app, image, {
  experimentalOptions: { enable_exit_snapshot: true },
});
// ... use the Sandbox ...
await sb.terminate();
const image = await sb.experimentalGetExitSnapshot();
const sb2 = await modal.sandboxes.create(app, image);
```

EXPERIMENTAL: the API is subject to change.

## experimentalPause

```typescript
async experimentalPause(
  params: SandboxExperimentalPauseParams = {},
): Promise<void>
```

Save the Sandbox's state and stop its current session.

Only supported for persistent Sandboxes, which are created with
`experimentalPersistent: true`. If the Sandbox is already paused, this
method has no effect.

Running exec commands have up to the Sandbox's `drain_timeout_secs` to
finish. Call `experimentalResume()` to resume a paused Sandbox.

By default, returns when the pause request is accepted. Pass
`wait: true` to wait until the session being paused has fully stopped.

EXPERIMENTAL: the API is subject to change.

**Parameters** (`SandboxExperimentalPauseParams`)

Optional parameters for `Sandbox.experimentalPause()`.

* `wait?` (`boolean`): Wait for the session to stop before returning. Defaults to false.

## experimentalResume

```typescript
async experimentalResume(): Promise<void>
```

Resume a paused Sandbox from its saved state.

Only supported for experimental persistent Sandboxes.

EXPERIMENTAL: the API is subject to change.

## experimentalSetName

```typescript
async experimentalSetName(name: string): Promise<void>
```

Assign a name to a running V2 `Sandbox` that was created without one.

This is only supported for V2 Sandboxes.
A name may only be set once, and only on a Sandbox that has never had one;
afterwards the Sandbox can be looked up with
`client.sandboxes.fromName()`.

EXPERIMENTAL: the API is subject to change.

* `name`: Name to assign to the Sandbox. Must be unique within the App.

**Raises:**

* `AlreadyExistsError`: If another running Sandbox in the App already holds the name.
* `InvalidError`: If the server rejects the name as invalid.
* `ConflictError`: If the Sandbox already has a name or is no longer running.

## experimentalSnapshot

```typescript
async experimentalSnapshot(): Promise<SandboxSnapshot>
```

Snapshot the filesystem and memory of the Sandbox.

Returns a `SandboxSnapshot` which can be restored into a new Sandbox
with `client.sandboxes.experimentalFromSnapshot()`.

The Sandbox must have been created with `experimentalEnableSnapshot: true`.

EXPERIMENTAL: the API is subject to change.

## experimentalUpdateOutboundPolicy

```typescript
async experimentalUpdateOutboundPolicy(
  outboundPolicy: ExperimentalOutboundPolicy,
): Promise<void>
```

**Deprecated.** Use `Sandbox.setOutboundPolicy()` instead. Will be removed in version 0.13.0. The new policy replaces all existing policy configuration on the Sandbox; build a policy including any existing rules you want to keep. Only Sandboxes created with an `experimentalOutboundPolicy` can be updated this way; for Sandboxes created without one this fails, since header replacement is only set up at creation time. It also fails once the Sandbox's outbound policy has been set with `Sandbox.setOutboundPolicy()`.

Replace the outbound policy of a running Sandbox.

## getTags

```typescript
async getTags(): Promise<Record<string, string>>
```

Get tags (key-value pairs) currently attached to this Sandbox from the server.

## mountImage

```typescript
async mountImage(
  path: string,
  image?: Image,
  params?: SandboxMountImageParams,
): Promise<void>
```

Mount an `Image` at a path in the Sandbox filesystem.

* `path`: The path where the directory should be mounted
* `image`: Optional `Image` to mount. If undefined, mounts an empty directory.

**Parameters** (`SandboxMountImageParams`)

Optional parameters for `Sandbox.mountImage()`.

* `encryptionKey?` (`Uint8Array`): Customer-supplied encryption key used to decrypt the image. Use the same key that encrypted the snapshot.
* `experimentalEncryptionKey?` (`Uint8Array`)

## poll

```typescript
async poll(): Promise<number | null>
```

Check if the Sandbox has finished running.

Returns `null` if the Sandbox is still running, else returns the exit code.

## reloadVolumes

```typescript
async reloadVolumes(params?: SandboxReloadVolumesParams): Promise<void>
```

Reload all Volumes mounted in the Sandbox.

Blocks until the reload completes, or throws a `TimeoutError` on timeout
(the reload may still complete in the background).

**Parameters** (`SandboxReloadVolumesParams`)

Optional parameters for `Sandbox.reloadVolumes()`.

* `timeoutMs?` (`number`): Overall budget in milliseconds. Defaults to 55000.

## setOutboundPolicy

```typescript
async setOutboundPolicy(outboundPolicy: OutboundPolicy): Promise<void>
```

Replace the outbound policy of a running Sandbox.

The new policy replaces the Sandbox's whole outbound network
configuration: the `outboundPolicy` it was created or last set with, its
`outboundCidrAllowlist` and `outboundDomainAllowlist`, and its
`experimentalOutboundPolicy`. The `inboundCidrAllowlist` is unchanged.
Established connections that the new policy doesn't allow are
terminated.

`allowTlsDecryption` is fixed when the Sandbox is created, so the new
policy must keep it: `true` if the Sandbox was created with an
`outboundPolicy` that allows TLS decryption or with an
`experimentalOutboundPolicy`, `false` otherwise.

Fails for Sandboxes created with `blockNetwork: true`. Once a Sandbox's
outbound policy is set this way, its outbound allowlists and
experimental outbound policy can no longer be updated, and it can no
longer be memory-snapshotted.

If the Sandbox is still starting, this waits up to about a minute for it.
A Sandbox that has finished can't be updated. Updates are rate limited
per Sandbox.

## setTags

```typescript
async setTags(tags: Record<string, string>): Promise<void>
```

Set tags (key-value pairs) on the Sandbox. Tags can be used to filter results in `client.sandboxes.list`.

Setting tags replaces the Sandbox's entire tag set; passing an empty object clears all tags.

Tags can only be set while the Sandbox is running. Once the Sandbox has terminated, its tags
can still be read with `getTags` but can no longer be changed.

## snapshotDirectory

```typescript
async snapshotDirectory(
  path: string,
  params?: SandboxSnapshotDirectoryParams,
): Promise<Image>
```

Snapshots and creates a new `Image` from a directory in the running sandbox.

The resulting Image is retained for `ttlMs` (default: 30 days),
as a hard cutoff measured from creation — usage does not extend
the lifetime. Pass `ttlMs: null` to retain indefinitely.

The call has an overall `timeoutMs` budget (default: 55000). If it
elapses before a snapshot completes, the call is cancelled and an
error is thrown.

* `path`: The path of the directory to snapshot

**Parameters** (`SandboxSnapshotDirectoryParams`)

Optional parameters for `Sandbox.snapshotDirectory()`.

* `timeoutMs?` (`number`): Overall budget for the snapshot call, in milliseconds. Defaults to 55000. If it elapses before a snapshot completes, the call is cancelled and an error is thrown.
* `ttlMs?` (`number | null`): Lifetime of the resulting image in milliseconds, as a hard cutoff measured from creation. Defaults to 30 days. Pass `null` to retain the image indefinitely.
* `encryptionKey?` (`Uint8Array`): Customer-supplied encryption key used to encrypt the resulting snapshot. The same key is required when mounting the image. Modal does not persist the key.
* `experimentalEncryptionKey?` (`Uint8Array`)

**Returns:** Promise that resolves to an `Image`

## snapshotFilesystem

```typescript
async snapshotFilesystem(
  params?: SandboxSnapshotFilesystemParams,
): Promise<Image>
```

Snapshot the filesystem of the Sandbox.

Returns an `Image` object which can be used to spawn a new Sandbox with the same filesystem.

The call has an overall `timeoutMs` budget (default: 55000). If it
elapses before a snapshot completes, the call is cancelled and an
error is thrown.

**Parameters** (`SandboxSnapshotFilesystemParams`)

Optional parameters for `Sandbox.snapshotFilesystem()`.

* `timeoutMs?` (`number`): Overall budget for the snapshot call, in milliseconds. Defaults to 55000. If it elapses before a snapshot completes, the call is cancelled and an error is thrown.
* `ttlMs?` (`number | null`): Lifetime of the resulting image in milliseconds, as a hard cutoff measured from creation. Defaults to 30 days. Pass `null` to retain the image indefinitely.

**Returns:** Promise that resolves to an `Image`

## status

```typescript
async status(): Promise<SandboxStatus>
```

Get a snapshot of the Sandbox's lifecycle status.

Prefer the predicates on the returned `SandboxStatus` (`isRunning` and
`terminatedWithError`) for lifecycle decisions. To check for a specific state or termination
reason, compare `state` or `terminationReason`; they hold the closest value this version of the
SDK recognizes. For display and logging, use `stateName` and `terminationReasonName`, which
hold the values as reported.

Can be called after `detach()`.

```ts
const status = await sb.status();
if (status.terminationReason === "preempted") {
  sb = await modal.sandboxes.create(app, image); // Retry on a new host
}
```

## terminate

```typescript
async terminate(): Promise<void>
async terminate(params: { wait: true }): Promise<number>
```

**Parameters** (`SandboxTerminateParams`)

Optional parameters for `Sandbox.terminate()`.

* `wait?` (`boolean`): If true, wait for the Sandbox to finish and return the exit code.

## tunnels

```typescript
async tunnels(timeoutMs = 50000): Promise<Record<number, Tunnel>>
```

Get `Tunnel` metadata for the Sandbox.

Raises `SandboxTimeoutError` if the tunnels are not available after the timeout.

**Returns:** A dictionary of `Tunnel` objects which are keyed by the container port.

## unmountImage

```typescript
async unmountImage(path: string): Promise<void>
```

Unmounts an `Image` previously mounted at a path in the Sandbox filesystem.

* `path`: The mount path to unmount

## updateNetworkPolicy

```typescript
async updateNetworkPolicy(
  params: SandboxUpdateNetworkPolicyParams,
): Promise<void>
```

**Deprecated.** Use `Sandbox.setOutboundPolicy()` instead. Will be removed in a future release.

Updates the outbound network policy of a running Sandbox.

Established connections that the new policy no longer permits are terminated.
Fails once the Sandbox's outbound policy has been set with
`Sandbox.setOutboundPolicy()`.

**Parameters** (`SandboxUpdateNetworkPolicyParams`)

Parameters for `Sandbox.updateNetworkPolicy()`.

Each dimension is independent: `undefined` leaves that dimension unchanged,
while a defined value replaces it (an empty array blocks all egress for that
dimension; a wildcard entry such as `"0.0.0.0/0"` or `"*"` allows everything).

Currently, both dimensions must be provided (the underlying transport does
not yet support partial updates). This requirement will be relaxed in a
future release.

* `outboundCidrAllowlist?` (`string[]`)
* `outboundDomainAllowlist?` (`string[]`)

## wait

```typescript
async wait(): Promise<number>
```

## waitUntilReady

```typescript
async waitUntilReady(timeoutMs = 300_000): Promise<void>
```

Wait until the Sandbox is ready.

A Sandbox with a readiness probe is ready once the probe passes;
a Sandbox without one is ready once it starts.

* `timeoutMs`: Maximum total time to wait, in milliseconds.

**Returns:** A promise that resolves once the Sandbox is ready.

**Raises:**

* `TimeoutError`: If readiness is not reported before `timeoutMs`.

## Sandbox.events

Namespace for fetching exec, TCP, and HTTP activity in a Sandbox.

### fetch

```typescript
async *fetch(
  params: SandboxEventFetchParams = {},
): AsyncIterable<SandboxEvent>
```

Fetch Sandbox events in a time range, oldest first.

Each result reflects the event's latest known state when it was fetched.
Recent events may not appear yet.

Events correspond to command executions, HTTP requests, or TCP connections.
Exec events capture only the first argument passed to `exec()`. HTTP paths
exclude query strings.

**Parameters** (`SandboxEventFetchParams`)

Filters and time range for fetching Sandbox events.

* `since?` (`Date`): Inclusive start. Defaults to when the Sandbox was created.
* `until?` (`Date`): Exclusive end. Defaults to the current time.
* `eventType?` (`SandboxEventType`): Include only events of this type.
* `eventState?` (`SandboxEventState`): Include only events in this state.

```typescript
import { ModalClient } from "modal";

const client = new ModalClient();
const sandbox = await client.sandboxes.fromId("sb-...");
for await (const event of sandbox.events.fetch({
  since: new Date(Date.now() - 60 * 60 * 1_000),
  eventType: "exec",
  eventState: "completed",
})) {
  if (event.type === "exec") console.log(event.command, event.exitCode);
}
```

### tail

```typescript
async *tail(
  params: SandboxEventTailParams = {},
): AsyncIterable<SandboxEvent>
```

Fetch up to `count` of the most recent matching Sandbox events, oldest first.
This does not follow new events.

**Parameters** (`SandboxEventTailParams`)

Filters and count for fetching the most recent Sandbox events.

* `count?` (`number`): Maximum number of events, between 1 and 1,000. Defaults to 100.
* `eventType?` (`SandboxEventType`): Include only events of this type.
* `eventState?` (`SandboxEventState`): Include only events in this state.

```typescript
for await (const event of sandbox.events.tail({ count: 10, eventType: "http" })) {
  if (event.type === "http") console.log(event.method, event.path, event.statusCode);
}
```

## Sandbox.experimentalSidecars

Operations for managing sidecar containers that run alongside the
Sandbox's main container.

EXPERIMENTAL: the API is subject to change.

### create

```typescript
async create(
  name: string,
  image: Image,
  params?: SidecarCreateParams,
): Promise<SidecarContainer>
```

Start a new sidecar container in the Sandbox. The `Image` must
already be built by calling `Image.build()` before it is
passed to `create`.

**Parameters** (`SidecarCreateParams`)

Options for `SidecarService.create()`.

* `command?` (`string[]`): Command to run in the sidecar container on startup.
* `env?` (`Record<string, string>`): Environment variables to set in the sidecar container.
* `secrets?` (`Secret[]`): `Secret`s to inject into the sidecar container as environment variables.
* `workdir?` (`string`): Working directory of the sidecar container.
* `volumes?` (`Record<string, Volume>`): Mount points for Modal `Volume`s.
* `cloudBucketMounts?` (`Record<string, CloudBucketMount>`): Mount points for Modal `CloudBucketMount`s. Not supported for GPU Sandboxes.
* `outboundCidrAllowlist?` (`string[]`): List of CIDRs the sidecar is allowed to access. Independent of the main container; if not set, all CIDRs are allowed. An empty list blocks all external egress while preserving connectivity to the main container.
* `outboundDomainAllowlist?` (`string[]`): List of domain names the sidecar is allowed to access. Supports wildcard prefixes (`*.example.com`). Independent of the main container.
* `includeOidcIdentityToken?` (`boolean`): If true, the sidecar receives a MODAL\_IDENTITY\_TOKEN env var for OIDC-based auth (e.g. to AWS, GCP). The token identifies the sidecar container itself, not the main container. Not supported for GPU Sandboxes.
* `proxy?` (`Proxy`): `Proxy` to route the sidecar's outbound traffic through, giving it a static outbound IP of its own, independent of the main container. Not supported for GPU Sandboxes.
* `pty?` (`boolean`): Enable a PTY for the sidecar.
* `experimentalMemoryReserveConsumeMiB?` (`number`): Memory, in MiB, the sidecar consumes from the Sandbox's sidecar memory reserve (the `vm_sidecar_memory_reserve_mib` experimental option); unset consumes whatever is left of it. Ignored by Sandboxes without a reserve. Experimental.

### get

```typescript
async get(
  name: string,
  params?: SidecarGetParams,
): Promise<SidecarContainer>
```

Return a sidecar container by name.

**Parameters** (`SidecarGetParams`)

Options for `SidecarService.get()`.

* `includeTerminated?` (`boolean`): If true, return the latest container with the name even if it has terminated.

### list

```typescript
async list(params?: SidecarListParams): Promise<SidecarContainer[]>
```

Return all sidecar containers (not including the main container).

**Parameters** (`SidecarListParams`)

Options for `SidecarService.list()`.

* `includeTerminated?` (`boolean`): If true, include terminated containers.

## Sandbox.filesystem

Namespace for Sandbox filesystem APIs.

### copyFromLocal

```typescript
async copyFromLocal(localPath: string, remotePath: string): Promise<void>
```

Copy a local file into the Sandbox.

`remotePath` must be an absolute path to a file in the Sandbox.
Parent directories are created if needed. The remote file is overwritten
if it already exists.

**Raises:**

* `SandboxFilesystemNotADirectoryError`: a parent component of `remotePath` is not a directory.
* `SandboxFilesystemIsADirectoryError`: `remotePath` points to a directory.
* `SandboxFilesystemPermissionError`: write permission is denied in the Sandbox.
* `SandboxFilesystemError`: the command fails for any other reason.
* `Error`: `localPath` does not exist, is a directory, or cannot be read (`ENOENT`, `EISDIR`, `EACCES`).

### copyToLocal

```typescript
async copyToLocal(remotePath: string, localPath: string): Promise<void>
```

Copy a file from the Sandbox to a local path.

`remotePath` must be an absolute path to a file in the Sandbox.
Parent directories for `localPath` are created if needed. The local file
is overwritten if it already exists.

**Raises:**

* `SandboxFilesystemNotFoundError`: the remote path does not exist.
* `SandboxFilesystemIsADirectoryError`: the remote path points to a directory.
* `SandboxFilesystemFileTooLargeError`: the file exceeds the read size limit.
* `SandboxFilesystemPermissionError`: read permission is denied in the Sandbox.
* `SandboxFilesystemError`: the command fails for any other reason.
* `Error`: `localPath` points to a directory, or writing it is not permitted.

### listFiles

```typescript
async listFiles(remotePath: string): Promise<FileInfo[]>
```

List files and directories in a Sandbox directory.

`remotePath` must be an absolute path to a directory in the Sandbox.
Returns an array of `FileInfo` objects sorted by name.

**Raises:**

* `SandboxFilesystemNotFoundError`: the path does not exist.
* `SandboxFilesystemNotADirectoryError`: the path is not a directory.
* `SandboxFilesystemPermissionError`: read permission is denied.
* `SandboxFilesystemError`: the command fails for any other reason.

### makeDirectory

```typescript
async makeDirectory(
  remotePath: string,
  options?: { createParents?: boolean },
): Promise<void>
```

Create a new directory in the Sandbox.

`remotePath` must be an absolute path in the Sandbox.

When `createParents` is `true` (the default), any missing parent
directories are created and the call is idempotent (succeeds if the
directory already exists). When `createParents` is `false`, the immediate
parent must already exist and the path must not already exist.

**Raises:**

* `SandboxFilesystemNotFoundError`: the parent does not exist and `createParents` is `false`.
* `SandboxFilesystemPathAlreadyExistsError`: the path already exists and `createParents` is `false`.
* `SandboxFilesystemNotADirectoryError`: a path component is not a directory.
* `SandboxFilesystemPermissionError`: creation is not permitted.
* `InvalidError`: the operation is not supported by the mount.
* `SandboxFilesystemError`: the command fails for any other reason.

### readBytes

```typescript
async readBytes(remotePath: string): Promise<Uint8Array>
```

Read a file from the Sandbox and return its contents as bytes.

`remotePath` must be an absolute path to a file in the Sandbox.

**Raises:**

* `SandboxFilesystemNotFoundError`: the path does not exist.
* `SandboxFilesystemIsADirectoryError`: the path points to a directory.
* `SandboxFilesystemFileTooLargeError`: the file exceeds the read size limit.
* `SandboxFilesystemPermissionError`: read permission is denied.
* `SandboxFilesystemError`: the command fails for any other reason.

### readText

```typescript
async readText(remotePath: string): Promise<string>
```

Read a file from the Sandbox and return its contents as a UTF-8 string.

`remotePath` must be an absolute path to a file in the Sandbox.

**Raises:**

* `SandboxFilesystemNotFoundError`: the path does not exist.
* `SandboxFilesystemIsADirectoryError`: the path points to a directory.
* `SandboxFilesystemFileTooLargeError`: the file exceeds the read size limit.
* `SandboxFilesystemPermissionError`: read permission is denied.
* `SandboxFilesystemError`: the command fails for any other reason.

### remove

```typescript
async remove(
  remotePath: string,
  options?: { recursive?: boolean },
): Promise<void>
```

Remove a file or directory in the Sandbox.

`remotePath` must be an absolute path in the Sandbox. When `remotePath`
is a directory and `recursive` is `false` (the default), it is removed
only if empty. When `recursive` is `true`, the directory and all its
contents are removed. Recursive removal is not supported on all mounts —
`CloudBucketMount` does not support it.

**Raises:**

* `SandboxFilesystemNotFoundError`: the path does not exist.
* `SandboxFilesystemDirectoryNotEmptyError`: `recursive` is `false` and the directory is not empty.
* `SandboxFilesystemPermissionError`: removal is not permitted.
* `InvalidError`: the operation is not supported by the mount.
* `SandboxFilesystemError`: the command fails for any other reason.

### stat

```typescript
async stat(remotePath: string): Promise<FileInfo>
```

Return metadata for a single file, directory, or symlink in the Sandbox.

`remotePath` must be an absolute path in the Sandbox. If `remotePath` is
a symlink, the returned `FileInfo` describes the symlink itself, not
the target it points to.

**Raises:**

* `SandboxFilesystemNotFoundError`: the path does not exist.
* `SandboxFilesystemNotADirectoryError`: a non-leaf component of the path is not a directory.
* `SandboxFilesystemPermissionError`: a path component is not searchable.
* `SandboxFilesystemError`: the command fails for any other reason.

### watch

```typescript
async *watch(
  remotePath: string,
  params: {
    filter?: FileWatchEventType[];
    recursive?: boolean;
    timeoutMs?: number;
  } = {},
): AsyncIterable<FileWatchEvent>
```

Watch a path in the Sandbox for filesystem changes.

`remotePath` must be an absolute path in the Sandbox. If it points to a
file, events for that file are reported. If it points to a directory,
events for entries directly inside it are reported. Set `recursive: true`
to also receive events for all nested subdirectories. If `remotePath` is
a symlink, it is followed and events reference paths under the resolved
target.

Yields `FileWatchEvent` objects as changes occur, until either the
timeout elapses, the iterator is closed, or the Sandbox is terminated.

Optionally restrict the kinds of events emitted to those included in
`filter`. An undefined `filter` permits all types; passing an empty array
suppresses all events.

`timeoutMs` is truncated to whole seconds. Omit it to watch indefinitely.
When the timeout elapses, the iterator stops without raising an exception.

**Raises:**

* `SandboxFilesystemNotFoundError`: `remotePath` does not exist.
* `SandboxFilesystemPermissionError`: watch access is denied.
* `InvalidError`: the filesystem does not support watching.
* `SandboxFilesystemError`: the command fails for any other reason.

### writeBytes

```typescript
async writeBytes(
  data: Uint8Array | ArrayBuffer | Buffer,
  remotePath: string,
): Promise<void>
```

Write binary content to a file in the Sandbox.

`remotePath` must be an absolute path to a file in the Sandbox.
Parent directories are created if needed. The remote file is overwritten
if it already exists.

**Raises:**

* `TypeError`: `data` is not a `Uint8Array`, `ArrayBuffer`, or `Buffer`.
* `SandboxFilesystemNotADirectoryError`: a parent component of `remotePath` is not a directory.
* `SandboxFilesystemIsADirectoryError`: `remotePath` points to a directory.
* `SandboxFilesystemPermissionError`: write permission is denied.
* `SandboxFilesystemError`: the command fails for any other reason.

### writeText

```typescript
async writeText(data: string, remotePath: string): Promise<void>
```

Write UTF-8 text to a file in the Sandbox.

`remotePath` must be an absolute path to a file in the Sandbox.
Parent directories are created if needed. The remote file is overwritten
if it already exists.

**Raises:**

* `TypeError`: `data` is not a string.
* `SandboxFilesystemNotADirectoryError`: a parent component of `remotePath` is not a directory.
* `SandboxFilesystemIsADirectoryError`: `remotePath` points to a directory.
* `SandboxFilesystemPermissionError`: write permission is denied.
* `SandboxFilesystemError`: the command fails for any other reason.

## Sandbox.logs

Access persisted entrypoint logs emitted by this Sandbox.

Use `fetch()` to read logs from a UTC time
range and `tail()` to read the most recent
logs.

This is separate from `stdout` and
`stderr`, which expose the Sandbox's live output
streams.

### fetch

```typescript
async *fetch(params: SandboxLogFetchParams): AsyncIterable<LogEntry>
```

Fetch Sandbox entrypoint logs corresponding to a UTC time range and
optional filters.

Entries are returned in chronological order.

**Parameters** (`SandboxLogFetchParams`)

* `since` (`Date`): Start of the UTC time range.
* `until?` (`Date`): End of the UTC time range. Defaults to the current time.
* `source?` (`LogSource`): Filter by source: `stdout`, `stderr`, or `system`.
* `searchText?` (`string`): Filter by text contained in the log message.

**Returns:** An async iterable of `LogEntry` objects.

```typescript
import { ModalClient } from "modal";

const modal = new ModalClient();
const sandbox = await modal.sandboxes.fromId("sb-...");

for await (const entry of sandbox.logs.fetch({
  since: new Date(Date.now() - 60 * 60 * 1_000),
  source: "stdout",
})) {
  process.stdout.write(entry.message);
}
```

### tail

```typescript
async *tail(params: SandboxLogTailParams = {}): AsyncIterable<LogEntry>
```

Fetch the most recent Sandbox entrypoint logs.

Entries are returned in chronological order.

**Parameters** (`SandboxLogTailParams`)

* `entries?` (`number`): Number of log entries to return. Defaults to 100.
* `source?` (`LogSource`): Filter by source: `stdout`, `stderr`, or `system`.

**Returns:** An async iterable of `LogEntry` objects.

```typescript
import { ModalClient } from "modal";

const modal = new ModalClient();
const sandbox = await modal.sandboxes.fromId("sb-...");

for await (const entry of sandbox.logs.tail({ entries: 20 })) {
  process.stdout.write(entry.message);
}
```

## Sandbox.processes

Access processes started with `Sandbox.exec`.

### get

```typescript
get(
  idOrName: string,
  params?: ProcessGetParams & { mode?: "text" },
): Promise<ContainerProcess<string>>
get(
  idOrName: string,
  params: ProcessGetParams & { mode: "binary" },
): Promise<ContainerProcess<Uint8Array>>
get(idOrName: string, params?: ProcessGetParams): Promise<ContainerProcess>
```

Recover a process started with `Sandbox.exec` in this Sandbox.

You can recover a process for up to 600 seconds after it exits, as long as
the Sandbox is still running.

Save the Sandbox's `sandboxId` and the process ID from
`ContainerProcess.processId` when you start the process.
In another program, use the saved IDs:

```ts
const sandbox = await client.sandboxes.fromId(savedSandboxId);
const process = await sandbox.processes.get(savedProcessId);
```

**Parameters** (`ProcessGetParams`)

Options for `ProcessService.get()`.

* `mode?` (`StreamMode`): Output and input mode; defaults to text, as for Sandbox.exec().
