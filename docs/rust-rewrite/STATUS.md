# Holm in Rust: where it stands

Last updated: 2026-12-12.

## Which branch is which

| Where | What |
| --- | --- |
| Pull requests `ademerci/Holm#48` to `#51` (fork `M3M0KA`, branches `feature/rust-core`, `-platform`, `-ui`, `-app`) | The Rust app as it is under review: all features up to 2.9.1 (group chats, video calls, 2FA, lyrics, languages, winter, own devices, Antigravity), its own CI `rust-ci.yml`. Built on Linux only. `#47` is closed. |
| `fix/rust-app-windows` in `Holm-rust-next` (local, not pushed) | `feature/rust-app` (`7216152`) plus the Windows fixes below. **Work here.** |
| `feature/rust-rewrite` in `Holm-rust` (local, not pushed) | The older local line. Its fixes are carried over to `fix/rust-app-windows`; its own ports of lyrics, 2FA, groups, settings lock duplicate what `#48` to `#51` already hold and are not carried over. Keep for reference, do not build on it. |
| `main` | C# app, now 2.9.2 (security hardening). Not merged into the Rust branches yet. |

## What `fix/rust-app-windows` adds to the pull requests

1. **Builds on Windows.** The pull requests did not compile there: the Linux crate pulled in
   `wayland-sys`, the WinRT ABI lacked `RuntimeType` impls (also for the new camera interfaces),
   two Win32 functions had clashing declarations, a few Windows-only lints.
2. Closed notch no longer shows "Listening" all the time on Windows.
3. Notch opens on hover on Windows, draws sharp, idles quietly.
4. Sharp text on scaled displays; every catalog text is shown translated (hook
   `holm_ui::l10n::set_translator`, set to the app's `L10n::t`; off in the self-test).
5. Notch shrinks over a maximized browser only when that is switched on.
6. Smooth opening: window and hit region reserved once, 60 Hz frame deadline, faster CPU drawing.
7. A click outside closes the open notch.
8. A panic is written to `error.log`; `settings.json` with a byte-order mark is read.

## Checks on 2026-12-12 (Windows)

- `cargo clippy --workspace --all-targets --locked -- -D warnings`: clean.
- Self-test of the release build with the owner's settings (language set to English): exit 0,
  60 frames per second while opening.
- Release build runs as `out\win-x64\Holm-2.9.1-rust-test-build.2.exe`: 12 MB, `chats.json`
  unchanged by the start, no setting lost.
- Full test suite: see the end of this file.
- Linux: not built or tested with these changes. `rust-ci.yml` will do it once pushed.
- Not checked by hand: hover with a real mouse, hub, chat, calls, settings pages.

## Open

- Merge `main` 2.9.2 and port its security hardening to Rust.
- Hover zone is about 20 px wider than the notch; dragging a slider out of the notch closes it
  (no `SetCapture`); text is measured again on every frame; glyph atlas never frees space.
- Windows autostart still points at the old C# test build `Holm-2.2.3-test-build.2.exe`.
- How the fixes reach the pull requests (push to the fork, or a pull request against
  `M3M0KA:feature/rust-app`): the owner decides. Nothing is pushed.
