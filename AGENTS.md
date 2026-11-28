# OmaLook — agent working notes

Native Linux mail/calendar/contacts/tasks/SMS client: **Rust backend daemon + Qt/QML UI** (runs under Quickshell),
Omarchy-themed, keyboard-first. Providers: Microsoft Graph (Exchange/Outlook), Gmail, others via `src/providers/`.
Renamed from "omarchylook" on 2026-10-12. `README.md` is the short entry point; this file, the [GitHub issues](https://github.com/amacieli/OmaLook/issues) and
`COMPONENT_REFERENCE.md` (master dependency/version guide, repo root) hold the working detail.

## Layout
- `src/` Rust: `main.rs` (launcher + HTTP backend), `email_daemon.rs` (sync), `providers/`, `db.rs` + `db/` (SQLite+FTS5),
  `compose.rs`, `outbox.rs`, `search.rs`, `invites.rs`, `calendar_daemon.rs`, `sms_daemon.rs`.
- `qml/` UI (`shell.qml`, `AppShell.qml`, `mail/ compose/ keys/ settings/ state/ views/ Ui/`); `plugin/omalook-compose/` C++ QML plugin.
- `tools/render/` WebKitGTK helper process that renders HTML mail to PNG (Qt's own renderer is not used for HTML).
- `docs/` plans and specs (KEYS.md, PLAN-*.md); `notes/` is **gitignored** personal notes.

## Build / run / test
- `./build.sh [--release] [--live] [--clean]` — builds to `./target` unless `OMALOOK_BUILD_DIR` is set (env, or `~/.config/omalook/build.env`; nothing machine-specific is committed). On the main PC that file points at `/mnt/d/omalook-build` because the project lives on NFS and building in-tree is very slow.
- `./build.sh --live` installs to `/opt/omalook` (first run asks sudo once). The running app uses `/opt/omalook/qml`, **not** the working tree: QML-only changes need deploy/relaunch to show up.
- Dev and live copies share port **27182**, `~/.config/omalook`, and the cache — close one before starting the other.
- Tests: `cargo test --lib` (the `--skip test_copy_to_clipboard` habit is harmless: that hanging test went with `qt_bridge/` in R4.2);
  node tests: `for t in tests/*.test.js; do node $t; done`.
- Rust toolchain via `$HOME/.cargo/env` (rustup, Rust 1.98.1, Qt 6.11.x). Perf target: launch → refreshed mail < 2 s.

## Hard-won rules
- Never let a Qt `Text` fetch remote URLs or use QtWebEngine inside Quickshell: both crash the shell (OL-004). HTML goes through `qml/mail/format.js` sanitiser or the render helper.
- Keyring service name is `omarchylook` (`src/token_store.rs`, `src/keyring_mgr.rs`; entries are `acct:<account id>`). It kept its pre-rename value on purpose: do not rename it (the rename once hid every saved sign-in).
- Account ids are `<provider>-<suffix>`; email lives in the accounts table, not in the keyring id. `(provider, email)` is unique.
- Delta sync (Graph `/delta`) is the sync path; purge only trusts a completed first walk. Don't reintroduce full-mailbox crawls.
- Search: keyword-style patterns; Graph body search needs the date-window workaround; target p50 < 50 ms on the 60k-row cache.
- QML text uses `root.normalFontSize` (no offsets); fonts are `"monospace"`; colours come from the Omarchy theme, not hardcoded.
- Text fields own their keys; global bindings apply only when no text field has focus. Document new bindings in `docs/KEYS.md`.

## Security rules (from `docs/REVIEW-2026-11-12.md`; details in the Hermes skill `omalook-secure-by-default`)
- Every backend route goes through the router + guard (token, no Origin, exact Host). Never add a route as a
  `first_line.contains(...)` arm, never send `Access-Control-Allow-Origin`. The guard (`src/http/guard.rs`, R1.3) refuses Origin,
  Sec-Fetch-* and any Host but `127.0.0.1:<port>`, and (R1.4) answers 401 without the per-launch session token
  (`src/http/session.rs`, `$XDG_RUNTIME_DIR/omalook/ui-<port>.token`, passed to the UI as `OMALOOK_TOKEN`). Internal clients
  must send that exact Host and `Authorization: Bearer <token>`. Curl: `curl -H "Authorization: Bearer $(cat $XDG_RUNTIME_DIR/omalook/ui-27182.token)" http://127.0.0.1:27182/accounts`.
- Never accept a filesystem path from a request. Files come from a UI pick/paste/drop registration or the spool.
- Anything that widens what an agent can do (MCP enable, scopes, tool allow) needs a UI confirmation, not just a request.
- Untrusted HTML goes only through the render helper or format.js. Never hand Qt Text a remote URL (including
  style url()); open links only through openExternal() (http, https, mailto).
- SQL: bound parameters only; LIKE with ESCAPE; FTS terms through search.rs quoting.
- No provider/network call on the accept thread or in a UI-blocking path. Daemon loops run under the supervisor.
- A new table with account_id goes into ACCOUNT_TABLES (a test enforces it). New dirs 0700, files 0600.
- Never log tokens, bodies, addresses or query strings. perf.log gets method + route name only.
- Every change ships its guard test: route auth test, sanitizer corpus case, delete-account sweep, purge cap.
- Scratch instances: OMALOOK_PORT + Backend.qml only; never hard-code 27182.

## Git
- Remote `origin` = github.com/amacieli/OmaLook. **No feature branches needed (user decision, 2026-10-16): lump all work together on the current branch (`main`) and commit there. Push only when the user asks.** Verify upstream is current before pushing or rebasing.
- `build.sh` is part of the project: **commit and push it with every other change** (user decision, 2026-10-24). The working tree may still hold other uncommitted work of the user's (staged deletions of the old Python backend): **stage selectively, never `git add -A`, and leave that out unless asked.** (There is no `omalook` symlink in the project root any more; there is no `run.sh` either: run the dev build with `QML_DIR=$PWD/qml <build dir>/debug/omalook` (the build script prints the exact line), after closing the live app.) `packaging/` is tracked; include its changes when they are part of the work.
- Work is tracked in GitHub issues (https://github.com/amacieli/OmaLook/issues), not in a file. File an issue when you find work; title it `OL-NNN: …` (the old IDs OL-001..OL-095 are kept in titles; never reuse one, next is OL-096); close it or comment when you fix it. Commit message states what was verified and cites the issue (`Refs #N` / `Fixes #N`). The retired `docs/TRACKER.md` is in git history (last at commit 4f35669).
- Asking before restarting the running app or `--live` deploys is expected.

## Delegation
Haiku is fine for docs, renames, QML plumbing with a stated check (`cargo check`, `qmllint`, tests). Keep on Sonnet: auth/token code, async/`Send` boundaries,
shared types, sync correctness, and anything where the root cause is unknown.
