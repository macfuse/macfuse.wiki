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

## Types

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

## Mounting Volumes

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

## Reading Message Body

A received `MFMessageRef` contains a serialized FUSE request body. The body
starts with `struct fuse_in_header`.

```c
ssize_t body_size = MFMessageGetBodySize(message);
if (body_size < 0) {
    return -1;
}

const struct iovec *body_buffers = NULL;
ssize_t body_count = MFMessageGetBodyBuffers(message, &body_buffers);
if (body_count < 0) {
    return -1;
}
```

The complete message body is the concatenation of the returned `iovec` entries
in array order.

The returned array and the memory referenced by each entry are borrowed from
`message`. They remain valid only while the message remains retained. Do not
free or modify the array.

## Sending Replies

Use `MFChannelSendMessage()` to send one complete serialized FUSE reply body.
The first bytes should be `struct fuse_out_header`, followed by any
operation-specific payload.

```c
static int send_empty_reply(MFChannelRef channel, uint64_t unique)
{
    struct fuse_out_header out = {
        .len = sizeof(out),
        .error = 0,
        .unique = unique,
    };

    const struct iovec reply[] = {
        { .iov_base = &out, .iov_len = sizeof(out) },
    };

    ssize_t sent = MFChannelSendMessage(channel, reply, 1);
    return sent < 0 ? -1 : 0;
}
```

The channel does not retain the `iovec` array or the memory referenced by it.
Those buffers need to remain valid only for the duration of the call.

## Reply Buffers

Some requests can carry a reply buffer. A reply buffer is transport-provided
storage for reply payload bytes. It is useful for read-like operations where
copying large payloads into a channel reply would be inefficient.

Ask for the optional reply buffer with `MFMessageGetReplyBuffer()`:

```c
void *reply_buffer = NULL;
ssize_t reply_capacity = MFMessageGetReplyBuffer(message, &reply_buffer);

if (reply_capacity < 0) {
    return -1;
}

if (reply_capacity == 0) {
    /* No reply buffer is attached. Send a normal in-channel reply. */
}
```

The returned pointer is borrowed from `message`. It remains valid only while
the message remains retained. Do not free or unmap it.

A reply buffer is not part of the request body:

- It is not included in `MFMessageGetBodySize()`.
- It is not returned by `MFMessageGetBodyBuffers()`.
- It does not change `struct fuse_in_header.len`.
- It is not the same thing as a second body buffer for `FUSE_WRITE`.

### Sending a Reply-Buffer Reply

When you use a reply buffer, the payload bytes are written to the borrowed
buffer and are not sent in the channel reply body.

The channel reply body contains:

1. `struct fuse_out_header`
2. `struct fuse_reply_buf_out`

The Darwin extension structure is:

```c
struct fuse_reply_buf_out {
    uint32_t size;
    uint32_t padding;
};
```

`size` is the number of valid payload bytes written at the beginning of the
reply buffer. `padding` must be zero.

```c
static int send_error_reply(MFChannelRef channel, uint64_t unique, int error)
{
    struct fuse_out_header out = {
        .len = sizeof(out),
        .error = -error,
        .unique = unique,
    };

    const struct iovec reply[] = {
        { .iov_base = &out, .iov_len = sizeof(out) },
    };

    ssize_t sent = MFChannelSendMessage(channel, reply, 1);
    return sent < 0 ? -1 : 0;
}

static int send_read_reply(MFChannelRef channel,
                           MFMessageRef message,
                           uint64_t unique,
                           const void *data,
                           size_t data_size)
{
    void *reply_buffer = NULL;
    ssize_t reply_capacity = MFMessageGetReplyBuffer(message, &reply_buffer);
    if (reply_capacity < 0) {
        return -1;
    }

    if (reply_capacity > 0) {
        if (data_size > (size_t)reply_capacity) {
            return send_error_reply(channel, unique, EIO);
        }

        /*
         * The payload data should be written directly to the reply buffer
         * instead of allocating a new buffer and copying its contents to the
         * reply buffer later. This prevents unnecessary memory copying.
         */
        memcpy(reply_buffer, data, data_size);

        struct fuse_out_header out = {
            .len = sizeof(struct fuse_out_header) +
                   sizeof(struct fuse_reply_buf_out),
            .error = 0,
            .unique = unique,
        };

        struct fuse_reply_buf_out rbout = {
            .size = (uint32_t)data_size,
            .padding = 0,
        };

        const struct iovec reply[] = {
            { .iov_base = &out, .iov_len = sizeof(out) },
            { .iov_base = &rbout, .iov_len = sizeof(rbout) },
        };

        ssize_t sent = MFChannelSendMessage(channel, reply, 2);
        return sent < 0 ? -1 : 0;
    }

    struct fuse_out_header out = {
        .len = sizeof(struct fuse_out_header) + data_size,
        .error = 0,
        .unique = unique,
    };

    const struct iovec reply[] = {
        { .iov_base = &out, .iov_len = sizeof(out) },
        { .iov_base = (void *)data, .iov_len = data_size },
    };

    ssize_t sent = MFChannelSendMessage(channel, reply, 2);
    return sent < 0 ? -1 : 0;
}
```

If the payload does not fit in the reply buffer, fail the request.