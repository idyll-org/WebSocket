# WebSocket

WebSockets for [Idyll](https://github.com/idyll-org/Idyll), by
[RFC 6455](https://www.rfc-editor.org/rfc/rfc6455): a client over `ws://` and
`wss://`, and a small server for a `Std.Net` listener.

```idris
use Std.Tuple (fst, snd)
use WebSocket (Socket, connect, sendText, receive, close, errorMessage)
use WebSocket.Message.*

main : () -> () ! Eff
main u = case connect "wss://echo.example.com/" of
  Err e -> putStrLn (errorMessage e)
  Ok ws ->
    let s = sendText ws "hello" in
    case receive ws of
      Ok got ->
        let shown = case fst got of
                      Text t -> putStrLn t
                      _ -> ()
        in
        let c = close (snd got) 1000 "done" in
        ()
      Err e -> putStrLn (errorMessage e)
```

A connection is a `Socket`, and a `Socket` is a value. `receive` answers a
message together with the socket as it is after it -- what was read past the
message, the pieces of one still arriving in fragments, whether a close was
sent -- and the next `receive` takes that one. Sending changes nothing, and
answers only whether the message went.

A message is whole when it arrives: `Text`, `Binary`, `Ping`, `Pong` or
`Close code reason`. Fragments are joined first. A ping has already been
answered with its pong when `receive` hands it over, and a close with the
closing frame back.

`receiveWithin millis ws` waits only so long and answers `Nothing` if nothing
came, keeping in the socket whatever it read of a message that has not
finished arriving. A loop with other things to do between messages -- a
heartbeat to send, a queue to look at -- is written with it.

## Requirements

WebSocket uses `Std.Net` and `Std.Tls`, which come with
[Idyll PR #87](https://github.com/idyll-org/Idyll/pull/87). Until it is merged
and released, the released `idyll` does not have them, and this package does
not build with it: build Idyll from that branch.

## The rules it keeps

What the protocol forbids is refused the way RFC 6455 says: the connection is
failed with a close frame of the right code, and the call answers
`Protocol code why`.

| what the peer did | closed with |
|---|---|
| a reserved bit or opcode; a client frame not masked, or a server frame masked; a control frame fragmented or longer than 125 bytes; a continuation with nothing to continue, or a new message before the last ended; a close code no endpoint may send | 1002 |
| a text message, or a close reason, that is not UTF-8 | 1007 |
| a message larger than `maxMessage` (4 MiB unless set), or in more fragments than `maxFragments` (4096) | 1009 |

A failure is an `Error`: `Io` for the stream underneath, `Handshake`,
`Protocol code why`, `Closed code why` for a connection that has ended
(`1006` where it ended with no closing handshake), and `Invalid` for what
cannot be sent. `errorMessage` says it in words and `closeCode` gives its
code; `use WebSocket.Error.*` to match on it.

Lengths in 7, 16 and 64 bits are read and written, and a length written in
more bytes than it needs is refused with 1002. A stream that ends with no
closing handshake is `Closed 1006`. A close goes with `close`, which marks
the socket closed and waits for the peer's; `send` refuses one.

**The randomness is not what RFC 6455 asks for.** A client masks its frames,
and makes its handshake key, with bytes from `Std.Random`, which is not a
cryptographic source: fast, but predictable to someone who can see enough of
its output. RFC 6455 (section 10.3) asks for keys an attacker cannot predict,
since masking is there to keep a client's frames from being read by proxies
as requests of their own. Until Idyll's standard library has a cryptographic
source of randomness, treat the masking as what it is: the form of the
protocol, not its protection. Everything random comes from one function, so
the change will be one line.

## Configuring

Start from `defaults` and change what matters, with `Config` in scope so
that its fields can be named:

```idris
use Std.Collections.Vector as V
use WebSocket (Config, defaults, connectWith)

-- ...
connectWith { defaults | maxMessage = 1048576, protocols = V.fromList #["chat"] } url
```

| field | |
|---|---|
| `maxMessage` | the largest message a receive puts together, in bytes |
| `fragmentSize` | cut each message sent into frames of this many bytes; 0 sends one frame |
| `protocols` | the subprotocols a client offers, best first, or a server accepts; `protocolOf ws` is the one chosen |
| `headers` | more headers for a client's handshake: an `Origin`, an `Authorization` |
| `authority` | a PEM file of one more certificate authority to trust for `wss://` |
| `maxFragments` | the most fragments one message may come in |
| `handshakeTimeout` | how long the whole opening handshake may take, in milliseconds |
| `writeTimeout` | how long one frame may take to write, in milliseconds: a peer that reads nothing cannot hold a sender for ever |
| `closeTimeout` | how long `close` waits for the peer's closing frame, in milliseconds |

`protocols` and `headers` are `Vector`s (`Std.Collections.Vector`).

A URL, a subprotocol or a header that could end a line of the handshake and
start another -- a line break, a space in the target, a name that is not a
token -- is `Invalid`, and nothing is sent. A server reads a head of at most
16 KiB, and refuses one with a bare CR, a NUL, a folded line, a line with no
colon, or other than one `Host` and one `Sec-WebSocket-Key`; it answers a
method other than GET with 405 and `Allow: GET`, and an old version with 426
Upgrade Required.

## A server

`accept stream` answers the handshake on a stream a listener took, and
`serveOn listener config handler` gives each connection a thread of its own:

```idris
use Std.Net as Net
use Std.Tuple (fst, snd)
use WebSocket (Socket, serveOn, defaults, receive, sendText)
use WebSocket.Message.*

@terminating
echo : Socket -> () ! Eff
echo ws = case receive ws of
  Ok got -> case fst got of
    Text t -> let s = sendText (snd got) t in echo (snd got)
    Close code why -> ()
    _ -> echo (snd got)
  Err e -> ()

main : () -> () ! Eff
main u = case Net.listen "127.0.0.1" 9001 of
  Ok l -> serveOn l defaults echo
  Err why -> putStrLn why
```

`requestOf ws` is what the client asked for: `requestTarget` gives its
target, such as `/chat?room=1`, and `requestHeaders` its headers. For
`wss://`, make the stream with `Std.Tls.accept` first. A handler that gives
up (`abort`) ends its own connection's thread, which says why on standard
error.

## Underneath

`WebSocket.Frame` reads and writes single frames, purely, and
`WebSocket.Handshake` builds and checks the handshake's texts; both are
public, for a test or a proxy that needs them. `sha1` is here too, because
the handshake needs it. SHA-1 is broken for collisions: use it for nothing
that matters.

## What it does not do

- **permessage-deflate** (RFC 7692) is not offered: there is no deflate for
  Idyll yet. A server that chooses an extension anyway is refused at the
  handshake.
- A text message is checked as UTF-8 once it is whole, not frame by frame, so
  a bad one is refused when it has all arrived rather than at its first bad
  byte.
- One TLS stream cannot be read on one thread while another writes to it:
  `Std.Tls` holds a session's lock for as long as a read waits. Keep a
  connection on one thread, and use `receiveWithin` to make room for sending.
- No redirects, proxies or cookies.

## AI disclosure

WebSocket is written with AI coding agents: Anthropic's Claude, through Claude
Code. Most of the code, the tests, the documentation and the commit messages
in this repository were written by an agent, under the direction of the
project's author, who decides the design and what goes in. Read it, and rely
on it, with that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
WebSocket = { git = "https://github.com/idyll-org/WebSocket", branch = "main" }
```

## Testing

`idyll test` runs the tests: hashes and UTF-8 against published vectors,
frames against RFC 6455's examples, and connections -- over TCP and TLS --
against servers on 127.0.0.1. The TLS tests use `tests/tls/`, a certificate
authority made for them alone and a server certificate it signed; run them
from the package's directory.

## Licence

BSD 3-Clause: see [LICENSE](LICENSE).
