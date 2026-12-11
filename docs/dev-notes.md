# Developer notes

Setup and commands live in [README.md](../README.md). Current work is in
[PLAN.md](../PLAN.md); device-specific results are in
[hardware validation](hardware-validation.md).

## Runtime

- Use official `mcp.server.MCPServer` from `mcp>=2.3,<3`, not standalone FastMCP.
- `uv sync --locked` installs the tracked lockfile, including the dev group. `.mcp.json`
  launches `uv --directory ${CLAUDE_PROJECT_DIR:-.} run --no-sync flipper-mcp`; restart
  after code/dependency changes.
- Connection is lazy. A fresh stdio client can enumerate 64 tools and the
  `rf_triage` prompt without opening USB.
- SDK v2 executes sync tools on worker threads. Serialize complete device tool
  operations as well as serial transactions; the device has one CLI session.
  Registry tools never touch the device, so they skip the device lock.
  `flipper_interrupt` also skips it: it asks an active stream to stop, then
  waits for the bridge's transaction lock before sending Ctrl-C.
- Streams poll for MCP request cancellation and stop early, still sending
  Ctrl-C and waiting for the prompt so the link stays framed.
- Every tool except `flipper_cli` declares MCP hint annotations (read-only,
  destructive, open world) so clients can auto-approve reads and confirm writes
  or transmits. `flipper_cli` keeps the spec's worst-case defaults. Hints are
  advisory; `FLIPPER_ENABLE_TX` is the real transmit gate. Tests call every
  transmit tool with TX disabled, check it refuses without sending anything,
  and fail if a transmit tool is labeled read-only.
- Tools raise on bad input or failure. Never return an error string or dict.
  Structured results are Pydantic models; numeric limits live in the argument
  schema.

## Transport invariants

- Wait for a settled trailing prompt. Echo silence does not mean completion.
  Timeouts/disconnects retire the connection; the next operation reconnects.
- Interrupt bounded streams on exit, but do not send a stale Ctrl-C after an
  already-completed command.
- Enter `storage write` with **CR only**. CRLF inserted its LF as the first file
  byte on hardware. Preserve supplied content without adding a trailing newline.
- Reject command/path control characters. A failed storage-open must never
  pass file content back to the command interpreter.
- Use `python -m serial.tools.list_ports` through `uv run --no-sync` for device
  discovery. Filesystem glob tools may omit `/dev` character devices.

## Safety and interpretation

- Keep TX disabled by default, including raw CLI paths. A temporary process
  may enable it for an explicitly authorized operation, then must exit.
- Hardware frequency windows are not legal transmission permission.
- Known firmware error strings must become MCP errors, not successful results.
- Confirm app closure through `loader_info`. A launch or accepted key sequence
  cannot establish which screen is visible.
- RAW IR capture does not measure carrier frequency. Preserve timings and
  assumptions separately from any claimed decoded protocol or target response.
- Registry hashes check integrity, not publisher identity. Cache IDs must not
  escape their directory or write through symlink entries.

The test suite covers serial framing/concurrency, cleanup, safety gates, tool
hints, registry boundaries, IR parsing, and app lifecycle errors.
Hardware effects still need the separate checks in the validation report.
