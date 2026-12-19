# CLAUDE.md

## Language rules

- Respond to the user in Japanese.
- Commit messages: first line in English, all following lines in Japanese.
- Write code comments in Japanese.
- Use English for variable names, function names, and file names.
- Write `docs/` in English, including comments in sample code.
- Write `crates/gui/src/i18n/ja.rs` values in Japanese and `crates/gui/src/i18n/en.rs` values in English.
- Write `README.md` in English and `README.ja.md` in Japanese, and change both in the same change.
- In docs, code comments, and commit messages, use ASCII instead of these symbols. This does not apply to UI text.
  - Arrows: `->` `<-` `=>` `<=>` (not `→` `←` `⇒` `⇔`)
  - Dashes and ellipsis: `-` (not `—` `–`), `...` (not `…`)
  - Math: `x` (not `×`), `~` (not `≒`), `>=` `<=` (not `≥` `≤`)
  - Quotes: `"` `'` (not `“ ”` `‘ ’`)
  - Lists and marks: `1.` `2.` (not `①` `②`), `OK` / `NG` or words (not `✓` `✗` or emoji)

## Project

web-image-optimizer-rs: a tool that batch-resizes and compresses a folder of JPEG photos for the web and removes location data. Rust, with an egui GUI. It succeeds the Node.js (sharp) tool [web-image-optimizer](https://github.com/necotan/web-image-optimizer), called the "old version" below.

The specs are the source of truth for what to build; read the relevant section before implementing. This file covers how to work.

- `docs/requirements.md`: purpose, scope, functional and non-functional requirements, acceptance criteria, phases. Read it when changing what the tool does.
- `docs/design.md`: crates, core API, conversion pipeline, metadata handling, batch, GUI, decision log, open questions. Read the section for the area you change.

## Commands

`nasm` must be on `PATH` for every build. Without it the build still succeeds, but `mozjpeg` loses SIMD (design §4.4).

- `cargo test --workspace`: tests
- `cargo clippy --workspace --all-targets -- -D warnings`: lint
- `sh scripts/check.sh`: checks clippy cannot do (`nasm` on `PATH`, no UI crate under `wio-core`, no `=` version pins, no Node.js files)
- `cargo fmt --all`: format
- `cargo run -p wio-gui`: run the GUI
- `cargo run --release -p wio-core --example convert -- "<folder>" high`: run the conversion without the GUI (development only)
- `cargo build --release -p wio-gui`: distribution build

The Stop hook in `.claude/settings.json` runs the fmt check, clippy, tests, and `scripts/check.sh` when Claude finishes with changes to `.rs`, `.toml`, `.lock`, or `.sh` files, and sends failures back. The git `pre-commit` hook runs all but the tests; CI runs all four.

## After every change

- If behavior or a decision changed, update the spec in the same change. Record decisions and measurements in `docs/design.md` §11.

## Repository notes

- File-level layout and what each module does: `docs/design.md` §1.
- Integration tests in `crates/core/tests/` generate their test JPEGs in code.
- `.githooks/`: `pre-commit` (fmt, clippy, `scripts/check.sh`) and `commit-msg` (line 1 format). Enable once per clone: `git config core.hooksPath .githooks`.
- `docs/`: only the two specs are tracked; anything else there is git-ignored local notes.

## Rules

### Design and dependencies

- Before implementing anything that differs from `docs/design.md`, consult the user with the reason, and record the outcome in §11.
- Ask first before adding a crate that is not in design §2 or replacing one that is.
- Add crates with `cargo add` to get the latest stable version, and check the API on docs.rs before using it.

### Location data

- Removing location data is the most important feature of this tool (requirements F-05). Add and run a test for every change that affects it.
- When EXIF cannot be parsed, write the output without EXIF and report a warning. Losing EXIF is better than letting original metadata, and the location in it, pass through (design §4.5).

### core

- Keep user-facing text out of `core`. Return typed errors and events, so that the GUI decides what to show and in which language.

### i18n

- Put all user-facing GUI text in `Strings` in `crates/gui/src/i18n/`. No lint catches hard-coded text in the GUI.
- Keep state as enums and typed errors, not display text, so that a language change applies to what is already on screen.

### Old version

- It is a separate repository. To check its behavior, read [`resize.mjs`](https://github.com/necotan/web-image-optimizer/blob/main/resize.mjs).
- To compare output size and processing time, clone it outside this repository and run it there. Write scripts and hooks for this repository in shell, because `scripts/check.sh` rejects Node.js files.

### Comments

- Write only why: the reason for a choice, workarounds for library or OS quirks, and constraints the code alone does not show.
- Do not write what the code or names already say (e.g. "リサイズ処理", "ファイルを読み込む"). If there is no why to explain, write no comment.
- No decorative characters such as `---`, `===`, `***`.
- Use `///` on a `pub` or `pub(crate)` item when callers must know something to use it correctly: rules they must follow, what the return value means, or side effects. It shows on hover and in rustdoc. Put implementation reasons in `//`, either right after the `///` lines or inside the item next to the code they explain. Use `//` for all other comments.

## Git workflow

- The user creates branches, commits, pushes, opens PRs, merges, and pulls; `.claude/settings.json` denies these commands. Claude proposes branch names and commit messages instead.
- At the start of work, propose a branch name (`feature/xxx` or `fix/xxx`). Say no branch is needed only when the change touches nothing that ships: docs, README, CLAUDE.md, or code comments. Changes to UI text, CSS, config, or dependencies need a branch.
- After code changes, run `git status` and `git diff` (plus `git diff --staged` if anything is staged), then propose a commit message based on the actual diff.

## Commit messages

| Prefix | Use |
|---|---|
| fix | Bug fix |
| hotfix | Critical bug fix |
| add | New file or feature |
| update | Feature change (not a bug) |
| change | Spec change |
| clean | Cleanup, refactoring |
| disable | Disable, comment out |
| remove | Remove a file or feature |
| upgrade | Version upgrade |
| revert | Revert a change |

- Line 1: `<prefix>: <summary in English>`.
- The body is optional. For a small change that line 1 fully describes, write line 1 only. Otherwise add a blank line and 1 to about 4 Japanese bullets; do not pad to reach 4.
- Bullets name the concrete files, types, or functions changed and how. Do not explain causes or background unless the user asks.
- End each bullet with a noun for the change, such as 追加, 変更, 更新, 削除, 移動 (e.g. `〜を追加`, `〜に変更`, `〜の場所を更新`). Do not end with a verb form (`〜した`, `〜する`, `〜を描く`) or a bare verb stem (`〜で振り分け`, `〜を切り替え`).

```
fix: typo in GUI label text
```

```
add: GPS stripping for EXIF

- crates/core/src/metadata.rs に GPS IFD と 0x8825 ポインタの削除を追加
- Orientation の 1 への書き換えと IFD1 の削除を追加
- GPS 入り EXIF の加工結果を確認するテストを追加
```
