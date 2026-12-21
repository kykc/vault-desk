# macOS port roadmap

Status of the work to run VaultDesk on macOS, and what is left.

**How to track progress:** tick a task's box when it is done on the port branch or merged, update the phase table below, and add a line to the [log](#log). If a task turns out bigger or different than described, edit its text rather than leaving it stale.

## Progress

| Phase | Goal | Tasks done | Status |
|---|---|---|---|
| [1](#phase-1-usable-vault-client) | Usable vault client | 7 / 9 | In progress (branch `macos-port`) |
| [2](#phase-2-desktop-integration) | Desktop integration | 0 / 7 | Not started |
| [3](#phase-3-security-features) | Security features | 0 / 4 | Not started |
| [4](#phase-4-release) | Signed releases and updates | 0 / 7 | Not started |
| [5](#phase-5-passkey-provider) | Passkey provider | 0 / 4 | Not started |

Status values: Not started, In progress, Done, Blocked (say why in the log).

## Working on the port

Read this first when picking the work up again.

**Where things stand.** The code is on branch `macos-port`, as seven commits on top of v0.8.1. Each one passes fmt and clippy on macOS by itself. Phase 1 is 7 of 9 done. A release bundle has logged in to a real vault.

**Suggested next steps, in order:**

1. Finish the manual pass in Phase 1: sync from another device, item editing, attachments, export, Sends, the Cmd shortcuts other than lock, and two-step login, SSO or a second account where used.
2. Fork the repository and push `macos-port` and `macos-port-notes` there, so the macOS CI job runs for the first time. Windows CI is also the only check of the Windows side: nothing was built on Windows during this work.
3. Open an issue upstream that asks whether macOS support is wanted, and link the branch and this roadmap. Send pull requests only if the maintainer wants them, in the shape they ask for.
4. Start Phase 2 with the two tasks that close security gaps: lock on screen lock and sleep, then the clipboard.

**How the work is organized.** The aim is a branch the upstream maintainer could accept, so the code and our own notes are kept apart:

| Branch | Contents | Checked out at |
|---|---|---|
| `macos-port` | Only what could go upstream: code, the bundle script, the CI change, README edits. | the repository root |
| `macos-port-notes` | This roadmap. It shares no history with the code, so it cannot end up in a pull request. | `.notes/` |

In a fresh clone, get the notes next to the code with `git worktree add .notes macos-port-notes`, and add `/.notes/` to `.git/info/exclude`.

Commits on `macos-port` follow upstream's style: a short imperative subject with no prefix, then plain prose wrapped at 72 columns that says what changes for the user and why. One purpose per commit, and each commit must pass fmt and clippy. Keep references to these notes out of that branch.

**Commands** (from the repo root, on a Mac):

| Task | Command |
|---|---|
| Lint and test | `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` |
| Run with sample data, no server | `VAULTDESK_PROFILE=macport cargo run -p vault-desk -- --demo` |
| Build the app bundle | `./scripts/build-macos-app.sh` (about 3 minutes; add `CODESIGN_IDENTITY="name"` to avoid Keychain prompts after rebuilds) |
| Open the bundle | `open dist/VaultDesk.app` |
| Run the bundle with a log | `RUST_LOG=info dist/VaultDesk.app/Contents/MacOS/vault-desk` |
| Keychain round trip | `cargo test -p vault-desk-core secrets_roundtrip -- --ignored` |
| Which app is in front | `lsappinfo info -only name "$(lsappinfo front)"` |

`VAULTDESK_PROFILE` works in debug builds only. It keeps test data in `~/Library/Application Support/VaultDesk-<profile>`. Release builds always use `~/Library/Application Support/VaultDesk`, which is where a real login lives.

To check the UI without a person watching, capture only the app's window: get its window number from `CGWindowListCopyWindowInfo` filtered by process ID, then run `screencapture -x -o -l <number> out.png`. The terminal needs the Screen Recording permission.

**Where the macOS code lives:**

| File | Contents |
|---|---|
| `crates/app/src/platform.rs` | Windows implementation, then the non-Windows stubs. Each stub is a Phase 2 or 3 task. |
| `crates/app/src/platform/macos.rs` | App menu, Cmd+Q/H/M/W, quit when the window closes, links and Dock clicks from macOS. |
| `crates/app/src/platform/unix.rs` | Single instance: lock file and Unix socket in the data folder. |
| `crates/app/src/app.rs` | `key!` picks Cmd or Ctrl for bindings. A show request also activates the app on macOS. |
| `scripts/build-macos-app.sh` | Bundle, icon, `Info.plist`, signing. |

**Things that cost time once already:**

- `KeyBinding::new` panics on `secondary-` keystrokes. Only `KeyBinding::load` resolves them. Use the `key!` macro or a literal `cmd-`.
- In files that import `gpui_kit::*`, the name `platform` means `gpui_kit::platform`. Write `crate::platform::...` there.
- Raising a window is not enough on macOS. Without `cx.activate(true)` the window drops behind the app that is in front.
- The toolkit does not quit the app when its last window closes on macOS. `platform/macos.rs` does that. Change it there when the tray icon arrives.
- Cmd+W calls `remove_window`, which skips the `on_window_should_close` hook in `app.rs`. That hook is what hides to the tray, so revisit Cmd+W with the tray task.
- `main.rs` allows dead code off Windows, because the stubs leave shared types unused. Narrow or remove that as stubs are filled in.
- `gpui-kit` uses its default `gpui-pre` backend, a snapshot of Zed's GPUI. Its sources are under `~/.cargo/registry/src/*/gpui-pre-0.3.15` and `gpui-pre-macos-0.3.15`; read them when an API is unclear.
- Key presses cannot be sent to the app from a script without the Accessibility permission, so shortcuts and menus need a person to test them.
- A release bundle signed ad hoc gets a Keychain prompt after every rebuild.

## Starting point

Checked on 2026-12-21 at v0.8.1 (`1fd46a9`).

- All Windows code sits behind `#[cfg(windows)]`, with a `#[cfg(not(windows))]` stub beside it. About 1,000 of the app's 24,000 lines are Windows implementations.
- `crates/core` (crypto, API, vault, importers) has no Windows code.
- The UI toolkit (gpui) supports macOS. `title_bar.rs` already leaves room for the traffic lights.
- `cargo check --workspace --all-targets` on macOS fails with one error: `platform::user_sid` has no non-Windows stub (`crates/app/src/passkey_pipe.rs:11`).
- The app has not been built or run on macOS yet. Everything marked "should work" below is untested.

## Phase 1: Usable vault client

Estimate: a few days. Result: an unsigned `.app` that logs in, syncs and edits the vault.

- [x] **Make it compile.** `user_sid` has a non-Windows stub, `pipe_server` is compiled on Windows only, and stub-only dead code is allowed off Windows (`main.rs`). fmt, clippy with `-D warnings` and the tests pass on macOS.
- [x] **First run.** The debug build (`--demo`) and the release bundle both open and draw correctly: title bar with traffic lights, fonts, icons, login screen. Added what macOS expects from an app: an app menu, Cmd+Q, Cmd+H, Cmd+M, Cmd+W, and quitting when the window closes (`crates/app/src/platform/macos.rs`). File dialogs and `cx.open_with_system` are not exercised yet; they fall under the manual pass below.
- [x] **Secret storage.** The `keyring` crate pulls in its Apple backend (`apple-native-keyring-store`) by default. The opt-in round-trip test passes on macOS and leaves no entry behind: `cargo test -p vault-desk-core secrets_roundtrip -- --ignored`. It writes and deletes one test entry in the login Keychain. Confirmed: an ad hoc signed bundle gets a Keychain prompt after each rebuild, because macOS ties the entries to the code signature. Set `CODESIGN_IDENTITY` when running `scripts/build-macos-app.sh` to sign with a stable certificate; the Developer ID signing in Phase 4 removes the prompt for users.
- [ ] **Core features pass.** Test by hand against a real server: login (password, SSO, 2FA by authenticator and email), sync, live sync, item editing, attachments, Sends, import, export, offline start, account switching. Also check here that the menu and Cmd shortcuts respond, and that a second launch brings the window forward. Confirmed so far (2026-12-21, release bundle, real server): master-password login, copying a password, restart with the saved session (asks for the master password only), locking, and a second launch bringing the running window forward.
- [x] **Shortcuts.** Bindings use Cmd on macOS and Ctrl elsewhere (`key!` in `crates/app/src/app.rs`). Tooltips and the search keycap show `⌘`. Multi-select uses Cmd+click. The README notes the difference.
- [x] **Single instance.** `crates/app/src/platform/unix.rs` holds a lock file in the data folder and listens on a Unix socket beside it. A second launch hands over its link and exits. Tested: the second process exits with code 0, and the first comes to the front, also from the Dock.
- [x] **`bitwarden://` links.** Decided: the macOS bundle does not declare the `bitwarden` scheme. The project's rule on Windows is to take the link only while VaultDesk waits for Duo, only when no other app owns it, and to give it back after. macOS has no way to do that: a scheme is declared in `Info.plist` and stays for as long as the app is installed, where it would compete with the official Bitwarden app. So on macOS `claim_link_scheme` returns `false` and Duo login uses the existing "paste the browser address" path, which the README now says. `forward_open_events` still passes on any link macOS delivers, so the code is ready if a temporary claim ever becomes possible.
- [x] **App bundle.** `scripts/build-macos-app.sh` builds `dist/VaultDesk.app` (26 MB) for the host architecture with an `.icns` icon, bundle ID `com.vaultdesk.app` and an ad hoc signature. Opening it twice leaves one instance. The source icon is only 256 px, so it looks soft at large sizes: supply a 1024 px image before release.
- [ ] **CI.** `.github/workflows/ci.yml` now runs on `windows-latest` and `macos-latest`. Tick this after the first green macOS run.

## Phase 2: Desktop integration

Estimate: about a week. Each task replaces a stub in `crates/app/src/platform.rs` unless noted.

- [ ] **Lock on screen lock and sleep.** Implement `watch_system_events` with the screen-lock distributed notification and `NSWorkspace` will-sleep notification. Until this is done, the vault only locks on the idle timer.
- [ ] **Tray icon.** Implement `Tray` with the `tray-icon` crate (it supports macOS) and set `TRAY_SUPPORTED`. Decide whether closing the window hides to the menu bar.
- [ ] **Autostart.** Implement `autostart_enabled` and `set_autostart` as a login item (`SMAppService`), including the `--hidden` start.
- [ ] **Window helpers.** Implement `hide_window`, `show_window`, `set_always_on_top` and `window_handle` with `NSWindow`. Showing already works: `show_window` raises the window and `app.rs` activates the app.
- [ ] **Screenshot exclusion.** Implement `set_capture_protection` with `NSWindow.sharingType = .none`. Note in the README that newer macOS capture APIs may not honour it.
- [ ] **Clipboard.** In `crates/app/src/clipboard.rs`, mark copied secrets with `org.nspasteboard.ConcealedType` so clipboard managers skip them, and compare the pasteboard change count instead of the text when clearing.
- [ ] **SSH agent.** Implement `ssh_agent::start` on a Unix socket with mode 0600 in place of the named pipe (`crates/app/src/ssh_agent.rs`, `pipe_server.rs`). Implement `process_path` and `process_name` for the approval prompt. Document how to set `SSH_AUTH_SOCK` or `IdentityAgent`.

## Phase 3: Security features

Estimate: one to two weeks.

- [ ] **Touch ID unlock.** Implement `hello::sign`, `supported` and `delete` with a Secure Enclave key guarded by biometrics (`crates/app/src/hello.rs`). Rename the user-facing "Windows Hello" strings per platform.
- [ ] **Process protection.** Implement `protect_process`: deny debugger attach (`PT_DENY_ATTACH`), disable core dumps, and ship with the hardened runtime. This is weaker than the Windows DACL approach; say so in the README.
- [ ] **Autotype.** Implement `autotype::register` (global hotkey) and `type_keys` (`CGEvent`) in `crates/app/src/autotype.rs`. Needs the Accessibility permission: detect when it is missing and guide the user. Set `NATIVE_HOOKS`.
- [ ] **FIDO2 security key for two-step login.** Implement `security_key::get_assertion`. Decide between AuthenticationServices (needs entitlements and an associated domain, which may not fit self-hosted servers) and a CTAP HID library.

## Phase 4: Release

Estimate: about a week. No Apple Developer account is needed for the baseline.

- [ ] **Universal binary.** Build `aarch64-apple-darwin` and `x86_64-apple-darwin` and merge with `lipo`.
- [ ] **Signing with a stable self-signed identity.** This is the baseline, and it needs no Apple Developer account. It mirrors Windows today, where the installer has no Authenticode signature (the README tells users to click through SmartScreen) and only the updater's own Ed25519 signature is checked. Create one self-signed code-signing certificate with a long validity, keep its key as a CI secret, and sign every release with it and with the hardened runtime. macOS ties Keychain access and privacy grants to the signing identity, so they survive updates; with an ad hoc signature they are lost on every build. Gatekeeper still blocks the first launch of a downloaded copy, so document the steps: on macOS 15 and later, System Settings > Privacy & Security > Open Anyway, or `xattr -dr com.apple.quarantine`. To verify: an update signed with the same identity reads the existing Keychain entries without a prompt. To decide: what to do if the key is lost (users are asked again once) or leaked (rotate it).
- [ ] **Notarization (optional).** Only if the maintainer has, or wants, an Apple Developer account: Developer ID certificate, `notarytool`, stapling. It removes the Gatekeeper step for users. Nothing else in Phases 1 to 4 should depend on it.
- [ ] **DMG.** Package the signed app as `VaultDesk-<version>-macos.dmg`.
- [ ] **Release workflow.** Add the macOS build to `.github/workflows/release.yml` and sign the DMG with the update key.
- [ ] **Updater.** `crates/core/src/update.rs` accepts only `-setup-x64.exe` assets and `crates/app/src/updater.rs` is off outside Windows. Pick the asset by platform and replace the app bundle instead of running an installer.
- [ ] **Docs.** Update the README: platform badge, install steps, shortcuts, the security notes that name Windows, and `--purge-data` uninstall steps.

## Phase 5: Passkey provider

Estimate: several weeks, with the most uncertainty. Can ship after everything else. It most likely needs an Apple Developer account, because an app extension has to be signed with entitlements and a provisioning profile; confirm this before any design work.

`crates/passkeys` and `crates/win-webauthn` (about 7,600 lines) implement the Windows passkey plugin API and do not carry over. macOS needs a credential provider app extension.

- [ ] **Design.** Decide the extension structure (most likely a Swift `ASCredentialProviderExtension` target calling into Rust), how it talks to the running app, and the build setup (Xcode project or equivalent). Write the decision into this section.
- [ ] **IPC.** Port the app side of the passkey channel (`crates/app/src/passkey_pipe.rs`, `crates/core/src/passkey_ipc.rs`) to a Unix socket or XPC, restricted to the extension.
- [ ] **Extension.** Implement passkey registration and assertion, and keep the system credential identity store in sync with the vault.
- [ ] **Settings and packaging.** Enable the Passkeys settings page on macOS, embed the extension in the app bundle, and add its entitlements and provisioning to the release workflow.

## Open questions

- Minimum macOS version to support.
- The plan does not assume an Apple Developer account. Without one there is no notarization, and three features need checking, because they may depend on entitlements that only a paid account can sign: the passkey provider extension (Phase 5, almost certainly), security keys through AuthenticationServices (Phase 3; a CTAP HID library avoids it), and Touch ID unlock bound to a Secure Enclave key (Phase 3; the fallback is a Touch ID prompt in front of a Keychain entry, which is weaker).
- `LSMinimumSystemVersion` is set to 11.0 in the build script as a placeholder. Confirm what the UI toolkit really supports.
- Mac App Store or direct download only. The sandbox would rule out autotype and complicate the SSH agent.

## Log

Newest first. One line per change: date, what changed, link to the PR or commit.

- 2026-12-21: Decided not to declare the `bitwarden://` scheme on macOS, to keep the project's rule of never holding the link permanently. Duo uses the paste path there.
- 2026-12-21: Release signing plan changed: a stable self-signed identity is the baseline, to match the unsigned Windows releases and not require an Apple Developer account. Notarization is optional.
- 2026-12-21: Split the work into seven commits on `macos-port` and moved this roadmap to its own branch, `macos-port-notes`.
- 2026-12-21: Added the "Working on the port" section.
- 2026-12-21: Confirmed that a rebuilt ad hoc signed bundle triggers a Keychain prompt. The build script now accepts `CODESIGN_IDENTITY`.
- 2026-12-21: Fixed: a second launch of the binary raised the window without activating the app, so it dropped behind again. The app now activates itself on a show request (`crates/app/src/app.rs`). Confirmed on the release bundle, including when the window is minimized to the Dock.
- 2026-12-21: A second launch brings the running window forward (release bundle).
- 2026-12-21: Restart with the saved session and locking confirmed on the release bundle.
- 2026-12-21: First real-vault login from the release bundle worked, and so did copying a password.
- 2026-12-21: Keychain round-trip test passes on macOS.
- 2026-12-21: Phase 1 started on branch `macos-port`. Done: compile fixes, first run, Cmd shortcuts, app menu, single instance, app bundle script. Windows builds were not re-run locally; the changes there are limited to `key!`, `shortcut()` and Cmd/Ctrl click.
- 2026-12-21: Roadmap written from an audit of v0.8.1. No port work started.
