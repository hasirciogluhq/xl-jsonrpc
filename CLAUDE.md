# xl-jsonrpc — notes for Claude

## What this repo is
- A JSON-RPC 2.0 library for xlang: `Content-Length` framing (`src/frame.xl`) and messages (`src/message.xl`). A package (`xlang.toml`, `root = "src"`), imported as `github.com/hasirciogluhq/xl-jsonrpc`. No `@entry` in `src/`.
- Messages stay text and are read by JSON Pointer through `std/encoding`; no JSON tree. Keep it that way unless a user needs one.

## Rules
- Repo content is English (code, comments, docs, commits). User chat is Turkish.
- Modern, compact xlang (`hasirciogluhq/xlang` CLAUDE.md): `String`/`Vec<T>` over raw pointers, no module prefix in names.
- The README API and layout tables match `src/` in the same change.
- Unit tests (`test/unit/*.test.xl`, run with `xl test`) import the package by its full name and reach no OS call.
- Releases: release-please on `main`, Conventional Commits; the manifest and `CHANGELOG.md` are set by release-please only. CI and releases call the shared workflows of xlang (`ci-v0`).
- File edits use the built-in Read/Edit/Write tools.
- **Never add `Co-Authored-By` trailers, "Authored by Claude" or any "Generated with Claude Code"** line to commits, PRs or files in this repo.
