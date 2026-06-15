## What is `MFMount.framework`?

`MFMount.framework` is the C interface for mounting macFUSE volumes and
exchanging FUSE messages with the macOS FUSE backend.

It is designed for FUSE library developers. If you already have a Linux,
FreeBSD, or custom user-space FUSE library, `MFMount` lets you keep your request
parser, dispatcher, and reply code while replacing the platform-specific mount
and transport layer with a native macFUSE channel.

Follow these steps to add support for macOS:

1. Create a channel and mount the volume through macFUSE.
2. Receive FUSE requests from the channel instead of reading bytes from
   `/dev/fuse`.
3. Send FUSE replies to the channel instead of writing bytes back to a
   device file descriptor.

The API is intentionally small. It is a protocol transport, not a file system
framework. Your library remains responsible for `FUSE INIT` negotiation, opcode
dispatch, request lifetime management, and reply construction.

## Why `MFMount.framework`?

On traditional FUSE platforms, a library usually mounts a volume, gets a
device file descriptor, then reads and writes FUSE messages as byte streams.

The new `FSKit` backend in macFUSE, which will eventually supersede the kernel
backend, no longer exposes a FUSE device file descriptor as the communication
endpoint. Instead, `MFMount.framework` provides a message-oriented channel
abstraction for sending and receiving FUSE messages.

- Mounting is performed by macFUSE.
- Requests and replies are message-oriented. One receive call returns one
  FUSE request, and one send call sends one FUSE reply.
- Large request payloads can be exposed as shared memory buffers.
  `FUSE_WRITE` payloads do not need to be copied unnecessarily.
- Selected replies can use transport-provided reply buffers.
  `FUSE_READ` payloads can be written directly into shared memory.
- The same channel API can also wrap the legacy device file descriptor when
  mounting a volume using the kernel backend instead of the new `FSKit`
  backend.

## Headers and Linking

Include the public `MFMount.h` header and link against `MFMount.framework`:

```c
#include <MFMount/MFMount.h>
```

`MFMount.framework` defines the transport API. FUSE protocol structures such as
`struct fuse_in_header`, `struct fuse_out_header`, and operation-specific
request and reply structures still come from your FUSE library's protocol
header, typically `fuse_kernel.h`.

Use only the exported functions in `MFMount.h`. The underlying XPC protocol and
mount service interfaces are private implementation details and can change.

## Core Types

MFMount uses opaque references:

| Type | Description |
| --- | --- |
| `MFChannelRef` | A message-oriented communication endpoint associated with a mount. |
| `MFMessageRef` | A message received from a channel. |
| `MFTypeRef` | The common opaque object type used by `MFRetain()` and `MFRelease()`. |

Functions whose names contain `Create` or `Copy` return owned objects. Release
them with `MFRelease()` when you are done. Use `MFRetain()` when an object must
outlive the current scope, for example when a request is processed
asynchronously.

## Event Loop

Most existing FUSE libraries have a platform layer that looks like this:

```text
mount volume

while true {
    receive request bytes
    dispatch request
    send reply bytes
}
```

With `MFMount`, the shape stays the same:

```text
channel = MFChannelCreate()
MFMount(channel, ...)

while true {
    message = MFChannelCopyNextMessage(channel)
    MFMessageGetBodyBuffers(...)

    dispatch request

    MFChannelSendMessage(channel, ...)
    MFRelease(message)
}

MFRelease(channel)
```

The important difference is that requests are no longer delivered as an
unstructured byte stream. They are delivered as message objects. A message owns
the request buffers and, when available, an optional reply buffer.

Your request object should therefore keep the `MFMessageRef` alive until the
request has been fully handled and no borrowed buffers are still in use.

## Mounting a volume

Use `MFChannelCreate()` to create a channel, then call `MFMount()` to mount the
volume and associate the channel with that mount.

```c
MFChannelRef channel = MFChannelCreate();
if (channel == NULL) {
    return -1;
}

MFMountResult result = MFMount(channel, mountpoint, options, quiet);
if (result != MFMountResultSuccess) {
    MFRelease(channel);
    return -1;
}
```

`mountpoint` is the path at which the volume should be mounted.

`options` is a comma-separated FUSE mount option string. Pass an empty string
when no options are required. Do not pass `NULL`.

```c
const char *options = "allow_others,volname=HelloWorld";
```

`quiet` controls whether macFUSE may show user-facing dialogs for setup and
recovery:

- Pass `false` for user-facing apps that should guide the user through helper
  installation, extension approval, or troubleshooting.
- Pass `true` for command-line tools, tests, and libraries that want failures
  reported only through the return value.

`MFMount()` returns an `MFMountResult`:

| Result | Description |
| --- | --- |
| `MFMountResultSuccess` | The volume was mounted successfully. |
| `MFMountResultUnsupporteOSVersion` | The running macOS version is not supported by this version of macFUSE. |
| `MFMountResultHelperToolsInstallationFailed` | Required macFUSE helper tools could not be installed. |
| `MFMountResultFileSystemExtensionNotFound` | The file system extension could not be found or registered. |
| `MFMountResultFileSystemExtensionRequiresApproval` | The user needs to approve or enable the file system extension in System Settings. |
| `MFMountResultUnexpectedFailure` | An unexpected failure occurred. |

For all result codes except `MFMountResultUnexpectedFailure`, `errno` is not
meaningful.

## Receiving Messages

Use `MFChannelCopyNextMessage()` to receive the next complete FUSE request:

```c
MFMessageRef message = MFChannelCopyNextMessage(channel);
if (message == NULL) {
    if (errno == EAGAIN) {
        return 0;
    }
    return -1;
}

/* Inspect and dispatch message. */

MFRelease(message);
```

In blocking mode, the call waits until a message is available, the receive is
interrupted, or the channel is closed. In non-blocking mode, it returns `NULL`
and sets `errno` to `EAGAIN` when no complete message is ready.

Use channel flags to control non-blocking receive behavior:

```c
MFChannelFlags flags = MFChannelFlagNone;
if (!MFChannelGetFlags(channel, &flags)) {
    return -1;
}

flags |= MFChannelFlagNonBlocking;
if (!MFChannelSetFlags(channel, flags)) {
    return -1;
}
```

To wait without relying on a file descriptor, use
`MFChannelWaitForNextMessage()`:

```c
int32_t ready = MFChannelWaitForNextMessage(channel, timeout);
if (ready > 0) {
    MFMessageRef message = MFChannelCopyNextMessage(channel);
    /* ... */
}
```

The timeout is in milliseconds. Pass `0` to poll and a negative value to wait
indefinitely. A positive return value means a message was available when the
wait completed; another thread can still consume it before this thread calls
`MFChannelCopyNextMessage()`.