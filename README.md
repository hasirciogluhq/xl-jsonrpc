# xl-jsonrpc

[JSON-RPC 2.0](https://www.jsonrpc.org/specification) for
[xlang](https://github.com/hasirciogluhq/xlang): `Content-Length` framing over
a byte stream (as LSP and DAP use it), reading messages, and writing requests,
notifications and responses.

No JSON tree is built. A message stays its text; a member is read by
[JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901) when it is needed, and
`params`, `result` and `id` are handed on as raw JSON text, so an `id` goes back
exactly as it came. JSON parsing and writing come from the standard library
(`std/encoding`).

## Install

```bash
xl pkg install github.com/hasirciogluhq/xl-jsonrpc
```

## Example

A server loop over stdin and stdout:

```xlang
from "std" import String, Stream, stdin
from "github.com/hasirciogluhq/xl-jsonrpc" import readMessage, writeMessage, Message, Kind, response,
    errorResponse, METHOD_NOT_FOUND

@entry fn main() -> i32 {
    local out = Stream(1, false)
    while true {
        local body = readMessage(stdin())
        if body.isNone() { return 0 }
        local msg = Message(body.unwrap())
        if msg.kind != Kind.Request { continue }
        local reply = errorResponse(msg.id.asStr(), METHOD_NOT_FOUND, "unknown method")
        if msg.method.equals("ping") { reply = response(msg.id.asStr(), "\"pong\"") }
        writeMessage(&out, &reply)
    }
}
```

## API

| Name | Content |
| --- | --- |
| `readMessage(input: *Stream) -> Option<String>` | The body of the next framed message; None at end-of-file or on a bad header. |
| `frame(body: *String) -> String` | `body` with its `Content-Length` header. |
| `writeMessage(output: *Stream, body: *String) -> bool` | Writes `body` framed. |
| `Message(text)` | `kind` (`Request`, `Notification`, `Response`, `Invalid`), `method`, `id` (raw JSON). |
| `Message.raw(ptr)`, `Message.string(ptr)`, `Message.params()` | A member as raw JSON, as a decoded string, the raw `params` (`null` when absent). |
| `request(id, method, params)`, `notification(method, params)` | Outgoing messages; `id` and `params` are raw JSON. |
| `response(id, result)`, `errorResponse(id, code, message)` | Responses; an empty `id` is written as `null`. |
| `quote(s: str) -> String` | A JSON string literal. |
| `PARSE_ERROR`, `INVALID_REQUEST`, `METHOD_NOT_FOUND`, `INVALID_PARAMS`, `INTERNAL_ERROR` | The error codes of the specification. |

## Layout

| Path | Content |
| --- | --- |
| `src/index.xl` | The package entry: re-exports the modules below |
| `src/frame.xl` | `Content-Length` framing |
| `src/message.xl` | Messages: reading and writing |
| `test/unit/` | Unit suites (`*.test.xl`, run with `run.sh`) |

## Test

```bash
test/unit/run.sh [path/to/xlc]
```

`XLANG_STD` points the script at the standard library.

## Releases

[release-please](https://github.com/googleapis/release-please) makes the
releases from Conventional Commits on `main` (`feat: ...`, `fix: ...`).
CI uses the toolchain pinned in `toolchain.env`.

## Used by

- [xl-lsp](https://github.com/hasirciogluhq/xl-lsp), the xlang language server.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
