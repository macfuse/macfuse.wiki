## Sandbox restrictions

When mounting a volume `MFMount.framework` connects to the `io.macfuse.mount` Mach service. The framework runs inside the calling process and is subject to its sandbox restrictions. If the sandbox denies access to this service, mounting fails before the request reaches the mount service.

### Diagnosis

Check Console for a sandbox denial containing:

```text
deny(1) mach-lookup io.macfuse.mount
```

A generic `Connection invalid` error alone does not establish that the sandbox caused the failure. See Apple's [Discovering and diagnosing App Sandbox violations](https://developer.apple.com/documentation/security/discovering-and-diagnosing-app-sandbox-violations) for more information.

### Resolution

For an application using App Sandbox, add the following entry to the application's `.entitlements` file, adding the service name to the array if the key already exists:

```xml
<key>com.apple.security.temporary-exception.mach-lookup.global-name</key>
<array>
    <string>io.macfuse.mount</string>
</array>
```

Rebuild, sign, and relaunch the application with the updated entitlements. Apply the entitlement to the executable that establishes the sandbox, rather than to `MFMount.framework`. See Apple's [Global Mach Service Temporary Exception](https://developer.apple.com/library/archive/documentation/Miscellaneous/Reference/EntitlementKeyReference/Chapters/AppSandboxTemporaryExceptionEntitlements.html).

If you control a custom sandbox profile, permit the same lookup in that profile:

```scheme
(allow mach-lookup (global-name "io.macfuse.mount"))
```

A command-line file system started directly by a sandboxed application or development tool inherits its parent's sandbox. Configure the parent application's entitlements or the launching tool's sandbox policy before starting the file system. Adding entitlements to a child executable does not relax an inherited sandbox. See Apple's [guidance on sandbox inheritance](https://developer.apple.com/documentation/security/discovering-and-diagnosing-app-sandbox-violations).

Alternatively, launch a helper application through `NSWorkspace` using `openApplication(at:configuration:completionHandler:)` instead of starting its executable directly. The application starts independently and does not inherit the caller's sandbox; its own sandbox configuration still applies. If the helper uses App Sandbox, it needs the mount-service lookup entitlement shown above.

These changes permit communication with the mount service. The sandbox must also allow the file system's normal operations, such as executing required helper tools, reading backing files, and accessing the network when needed.

## FSKit mounts fail when using `sudo`

FSKit mounts should run in the logged-in user's context. Running the file system as `root` through `sudo` or a system LaunchDaemon can make the macFUSE extensions unavailable. This is a mcOS limitation, not a macFUSE limitation.

### Diagnosis

Check whether the file system was launched with `sudo` or has an effective user ID of 0. Typical errors include:

```text
File system extension not found
mount: File system named macfuse not found
```

Extension registration and enablement are maintained per user. An extension visible to the logged-in user is not necessarily available to a process running as `root`[](https://github.com/macfuse/macfuse/issues/1192).

### Resolution

Launch the file system without `sudo` from the logged-in user's session. For a background file system, use a user LaunchAgent instead of a root LaunchDaemon, and enable the macFUSE file system extensions for that user.

Use a mount point accessible to the user. If the file system needs additional access to a backing file or device, arrange that access separately while keeping the FSKit file system process in the user's context.

## File system crashes or hangs after forking

A file system that daemonizes with `fork()` may crash or hang when the parent process has already started threads or initialized Apple frameworks.

### Diagnosis

Check stderr for these messages:

```text
fuse: forking a threaded process is unsafe, the child may crash or deadlock
fuse: forking after mount is not supported
```

Crash reports may also identify Objective-C class initialization in the child. A warning alone does not establish that the file system crashed, check the process's exit status and crash report.

After `fork()`, only the calling thread survives in the child. Locks and framework state may still refer to threads that no longer exist. Apple frameworks, Swift runtime state, and XPC connections cannot generally be reused safely in this state.

### Resolution

Run the file system in the foreground with `-f` when a GUI application or `launchd` manages its lifetime. For a separate file system process, prefer `posix_spawn()` or `Process` to start a fresh executable, and initialize the file system there.

Use libfuse's startup sequence instead of inserting a custom `fork()` between mounting and request processing. Once actual mounting has started, keep the file system in that process.

Objective-C fork-safety checks can be disabled by setting `OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES` in the envionment before launching a the file system binary or adding a `__DATA,__objc_fork_ok` section to the main Mach-O executable. Neither makes inherited locks or framework state safe to use after `fork()`.

## Mount call returns before the volume is ready

In libfuse on macOS, mounting is asynchronous. Returning successfully from `fuse_mount()` or `fuse_session_mount()` does not mean that the volume is attached and ready to use.

### Diagnosis

If accessing the mount point immediately after starting the file system returns missing files or shows the underlying directory, check whether attachment has completed. The `init` callback negotiates the FUSE connection, it is not a mount-completion notification. The server must process initial requests before macOS can finish mounting.

### Resolution

Start the request loop without waiting for mount completion. Keep serving requests while a separate thread, task, or supervising application checks attachment, for example with bounded `statfs(2)` polling that verifies the expected volume.

With standard libfuse daemonization, the waiting parent exits with status `0` only after all pending mounts succeed, or `1` if any fail or are canceled. A launcher should wait for that parent and check its exit status.

## Volume remains mounted or busy during shutdown

Stopping the request loop with `fuse_exit()` or `fuse_session_exit()` does not unmount the volume. Subsequent access may hang or fail because the mounted volume no longer has a server processing its requests.

### Diagnosis

Check whether shutdown stops the loop, closes the channel, or destroys the session before requesting an unmount. macOS may issue additional file system requests during unmounting, so the server must remain able to handle them.

### Resolution

Request an unmount through the API appropriate to your library:

| API | Unmount call |
| --- | --- |
| libfuse | `fuse_unmount(mountpoint, channel)` |
| libfuse3 (high-level API) | `fuse_unmount(fuse)` |
| libfuse3 (low-level API) | `fuse_session_unmount(session)` |

Keep the request loop running until unmounting completes and libfuse ends the loop. Unmounting is asynchronous on macOS; returning from the unmount call does not establish completion. Wait for the loop and worker threads to finish before destroying their state or terminating the process.

If unmounting is refused because files or directories are still in use, close those references and retry while keeping the server operational.

## Still having trouble?

If none of the troubleshooting steps resolve the problem, [open an issue in the macFUSE issue tracker](https://github.com/macfuse/macfuse/issues).
