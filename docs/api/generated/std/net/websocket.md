---
title: "std.net.websocket"
description: "Generated API reference for std.net.websocket."
sidebar:
  label: "std.net.websocket"
---

# API Reference: `std.net.websocket`

Source: `net/websocket.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

WebSocket client (RFC 6455): HTTP Upgrade handshake, masked client
frames, fragmented message reassembly, ping/pong, and the close
handshake — over plain TCP (`ws://`) or TLS (`wss://`).

Public APIs never expose raw C pointers; socket I/O goes through
`net` / `tls`, randomness through `crypto.fill`, the accept challenge
through `crypto.sha1` + `encoding.base64`. No C shims.

---

## Structs

### `const WsUrl = struct`

Parsed `ws://` / `wss://` endpoint. Slices borrow the input URL.


**Fields:**

- `host`
- `port`
- `resource`
- `secure`

### `const Config = struct`

**Fields:**

- `url`
- `headers`
- `timeout`

### `const Message = struct`

One received message. `payload` borrows the caller's `readMessage`
buffer; control messages (ping/pong/close) are returned like data.


**Fields:**

- `opcode`
- `payload`

### `const HeaderField = struct`

**Fields:**

- `name`
- `value`

### `const FrameHeader = struct`

**Fields:**

- `fin`
- `opcode`
- `payload_len`

### `const Client = struct`

**Fields:**

- `tcp`
- `secure`
- `encrypted`
- `conn_state`
- `frag`
- `frag_len`
- `frag_op`
- `frag_active`
- `on_message`
- `on_error`
- `on_open`
- `on_close`

**Methods:**

- `fn hardClose(...)`

  Silent teardown without a close frame. Idempotent.

- `fn state(...)`
- `fn isOpen(...)`
- `fn failProtocol(...)`
- `fn connect(...)`

  Connect + HTTP Upgrade handshake. `config.url` is borrowed only for
  the duration of the call.

- `fn close(...)`

  Protocol close: send a close frame, then tear down. Allowed from
  `open` (initiating) or `closing` (echoing the peer's close).

- `fn ping(...)`
- `fn onMessage(...)`

  Register the data-message handler (text, binary, and pong; ping and
  close are handled internally). Replaces any previous handler.

- `fn onError(...)`

  Register the error handler (protocol violations, oversized payloads,
  transport failures). Replaces any previous handler.

- `fn onOpen(...)`

  Register the open handler, fired once at the start of `listen()`.
  Replaces any previous handler.

- `fn onClose(...)`

  Register the close handler, fired with the peer's code/reason on a
  clean close handshake. Replaces any previous handler.

- `fn fireError(...)`
- `fn listen(...)`

  Event loop: read messages and dispatch to handlers until the close
  handshake completes or the connection fails. Ping is answered
  automatically; a peer close is echoed, `on_close` fires, and the
  function returns normally. Transport or protocol failures fire
  `on_error`, tear down, and return the error. `dest` stages inbound
  payloads — handler `Message.payload` borrows it and must not outlive
  the next `listen` iteration.

- `fn pong(...)`
- `fn pongReply(...)`

  Pong echoing a ping's payload (courtesy per RFC 6455 section 5.5.3).

- `fn writeText(...)`
- `fn writeBinary(...)`
- `fn writeFrame(...)`

  Send one frame. Data frames require `open`; control frames also work
  while `closing`. Control payloads are capped at 125 bytes; use
  `close()` for close frames.

- `fn writeRawFrame(...)`

  Unchecked frame encoder (masking + length framing + chunked write).
  Validation is the caller's job (`writeFrame` / `sendCloseFrame`).

- `fn sendCloseFrame(...)`
- `fn readMessage(...)`

  Read the next message into `dest`. Fragmented messages are reassembled
  (staged in a fixed internal buffer); control frames arriving
  mid-fragment are returned immediately without losing the partial
  message. Oversized payloads are drained and reported as `TooLarge`
  with the connection left usable.

- `fn checkUtf8(...)`
- `fn gotClose(...)`
- `fn drain(...)`
- `fn readHeader(...)`

## Functions

### `fn isValidCloseCode(`code`)`

Codes that must never appear on the wire (received ones are rejected).


### `fn opcodeValue(`op`)`

### `fn opcodeFrom(`b`)`

### `fn isControl(`op`)`

### `fn isWs(`scheme`)`

### `fn isWss(`scheme`)`

### `fn parsePortDigits(`text, fallback`)`

### `fn parseUrl(`url_text`)`

Parse a `ws://host[:port][/path]` URL (TLS for `wss://`). The query
string stays inside `resource`'s URL and is forwarded verbatim by the
handshake; `resource` itself is the path (`/` when empty).


### `fn closeCode(`msg`)`

Close status carried by a close message (`null` when absent).


### `fn challengeResponse(`seckey, dest`)`

`Sec-WebSocket-Accept` challenge for `seckey` (RFC 6455 section 1.3):
base64(sha1(seckey + GUID)). Returns the bytes written into `dest`.


### `fn writeTransport(`tcp, secure, encrypted, data`)`

### `fn readTransport(`tcp, secure, encrypted, dest`)`

### `fn readExact(`tcp, secure, encrypted, dest`)`

### `fn lowerByte(`c`)`

### `fn eqlLower(`a, b`)`

### `fn containsLower(`haystack, needle`)`

### `fn headerField(`line`)`

Split `line` at the first ':' into name/value (value trimmed). Returns
null when there is no colon.


### `fn copyHostZ(`host, host_buf`)`

### `fn handshake(`tcp, secure, encrypted, config`)`

### `fn readHttpHead(`tcp, secure, encrypted, buf`)`

### `fn checkHandshake(`resp, seckey`)`

### `fn findCrlf(`buf, start`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

## Enums

### `const OPCode = enum`

- `.continuation`
- `.text`
- `.binary`
- `.close`
- `.ping`
- `.pong`

### `const State = enum`

- `.connecting`
- `.established`
- `.closing`
- `.closed`

