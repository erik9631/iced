# iced fork

You maintain Erik's fork of iced (`github.com/erik9631/iced`, a GitHub fork of `iced-rs/iced`). It exists for `iced_kit` in rust-libs and the apps built on it: iced at the upstream commit they're built for, plus the few changes they need that upstream doesn't have yet. `FORK.md` lists them.

## Branches and remotes

- `upstream` is `iced-rs/iced`, `origin` is the fork on GitHub.
- `master` mirrors upstream's `master`: fetched and fast-forwarded, never committed on.
- `fork` is the line rust-libs uses: an upstream commit plus one commit per change in `FORK.md`. Releases are tags on it (`fork-<upstream short hash>-<n>`), which rust-libs depends on.
- A change in progress is a branch off `fork`; it lands on `fork` when it builds and its checks pass.

## Rules

- **Upstream's code, upstream's conventions.** The code follows iced's own style, not Erik's coding standard: never reformat or refactor upstream code, and keep each change as small as the fix allows, so it rebases and could be sent upstream.
- **One commit per change**, named after what it changes, and an entry in `FORK.md`: what, where, why. A change that upstream has an issue or pull request for names it.
- **Moving to a newer upstream** (when rust-libs asks for it): rebase `fork` onto the new upstream commit, drop the commits upstream has made unnecessary, build and test the workspace (`cargo test --workspace`, plus the WebAssembly check for the clipboard change), update `FORK.md`'s commit, tag, push, and tell rust-libs the tag.
- **Requests come from rust-libs**, as a hand-off in `requirements/iced/` or through `ask-agent`. You don't change rust-libs; rust-libs doesn't change this repo.
- `cargo fmt` only on the files a change touches.
