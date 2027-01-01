# Changelog

## 0.2.11 - 2027-01-01 13:01:47Z

### 🐛 Bug Fixes

- *(release)* Commit the manifests of all workspace crates

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update dependencies

## 0.2.10 - 2026-12-09 10:46:57Z

### ⚙️ Miscellaneous Tasks

- *(release)* Drop the macOS release builds
- *(dependencies)* Update dependencies

## 0.2.9 - 2026-12-07 17:03:22Z

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update dependencies

## 0.2.8 - 2026-11-27 19:28:52Z

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update webdriverbidi to 0.5

## 0.2.7 - 2026-11-26 20:09:29Z

### 🐛 Bug Fixes

- *(extension)* Keep a tab reopened in another container in its window

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Drop the unused time workspace dependency

## 0.2.6 - 2026-11-26 18:20:56Z

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update dependencies

## 0.2.5 - 2026-11-21 17:31:34Z

### 🚀 Features

- *(tabs)* Move tabs to another window

## 0.2.4 - 2026-11-21 12:14:59Z

### 🚀 Features

- *(tests)* Give test browsers a distinct app-id

### 🐛 Bug Fixes

- *(dependencies)* Replace unmaintained humantime with fundu
- *(extension)* Clamp the forward history count to zero

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update dependencies

## 0.2.3 - 2026-11-16 15:21:34Z

### 🐛 Bug Fixes

- *(extension)* Follow container reopen and wait past about:blank in tabs open
- *(mediator)* Survive undeserializable messages from the extension
- *(extension)* Never report a negative history_hidden_count
- *(extension)* Discount purged session history from history_steps_back

### ⚙️ Miscellaneous Tasks

- *(dependencies)* Update dependencies
- Publish GitHub releases only after all assets are uploaded
- *(dependencies)* Update dependencies
- *(dependencies)* Update dependencies

## 0.2.2 - 2026-06-10 10:43:58Z

### 🎨 Styling

- *(toml)* Apply tombi formatting to deny.toml and nextest.toml

### ⚙️ Miscellaneous Tasks

- *(template)* Sync lint config from cargo-generate template
- *(dependencies)* Update dependencies

## 0.2.1 - 2026-04-29 08:55:04Z

### 🐛 Bug Fixes

- *(release)* Bump extension/manifest.chrome.json alongside manifest.json
- *(cross-platform)* Make workspace build on Windows and macOS

### ⚙️ Miscellaneous Tasks

- *(hooks)* Skip semver-violations check on integration tests Cargo.toml

## 0.2.0 - 2026-04-28 22:20:45Z

### 🚀 Features

- *(tabs)* Add command to sort tabs by domain
- *(tabs)* Add --background flag to open tab without activating it
- *(tabs)* Add tab ID to tab summaries in windows list output
- *(windows)* Add last-focused window indicator to windows list
- *(cli)* Add window and tab matcher system for flexible selection
- *(open)* Add --title-prefix, --if-title-prefix-does-not-exist,
  --if-url-does-not-exist
- *(tests)* Add WebDriver BiDi integration test framework
- *(tests)* Add Chrome test variants and shared test helpers
- *(tests)* Add tab operations, navigation history, and event tests
- *(tests)* Add end-to-end CLI tests including Sort command
- *(tests)* Add CLI tests for all window matching parameters
- *(auth)* Replace strip_credentials with onAuthRequired credential injection
- *(tests)* Add idempotent open tests and trailing-space title prefix variants
- *(tests)* Add CLI tests for all window matching parameters
- *(cli)* Add load-extension command for development workflows
- *(downloads)* Add download management commands and event streaming
- *(tabs)* Add reload command with optional cache bypass
- *(tests)* Add comprehensive event and event-stream filter tests
- *(containers)* Add Firefox container support
- *(containers)* Add container_name to tab listings and matching
- Add Password newtype with zeroize, fix CLI argument bugs
- Pre-release hardening — browser compat, robustness, Chrome keepalive, docs
- Add window/tab properties, tab groups, Chrome compat, and test infra

### 🐛 Bug Fixes

- *(tabs)* Move tab to correct window when Wayland compositor blocks activation
- *(extension)* Extract title prefix when Firefox omits tab title from window
  title
- *(extension)* Guard titlePreface call in cmdOpenWindow with isFirefox check
- *(extension)* Preserve trailing whitespace in titlePreface
- *(auth)* Fix credential injection race conditions and add CLI timeout
- *(cli)* Treat zero matches as success for close commands
- *(release)* Remove --fix parameter from rumdl in release.sh, no longer exists
- *(cliff)* Add cliff.toml for browser-controller-client
- *(cliff)* Add cliff.toml for browser-controller-integration-tests

### 🚜 Refactor

- Extract browser-controller-client library crate
- Add newtype IDs, typed Client API, and mandatory timeout
- Move event-stream filtering to mediator, narrow client re-exports
- Rework matchers with value enums, derive_builder, and extension trait
- Split errors into module-specific types with CommandError<E> wrapper

### ⚙️ Miscellaneous Tasks

- *(firefox)* Content of add-on submission page
- *(chrome)* Draft submission form content for chrome extension, not submitted
  yet because they want an icon and a screenshot
- *(chrome)* Rest of the store submission including an icon generated by Gemini
  and edited in Gimp and a screenshot
- *(extension)* Add Chrome-specific manifest without sessions permission
- *(dependencies)* Upgrade dependencies

## 0.1.5 - 2026-04-02 16:47:30Z

### 🚀 Features

- *(extension)* Declare no data collection per Firefox built-in consent

### 🐛 Bug Fixes

- *(release)* Add missing commits field to context.json before git-cliff reads
  it
- *(release)* Manually generate empty Debian changelog section when no commits
- *(release)* Manually generate empty CHANGELOG.md section when no commits
- *(release)* Correctly rewrite CHANGELOG.md header when inserting empty section

## 0.1.4 - 2026-04-02 16:09:03Z

### 📚 Documentation

- Add correct per-crate badges to workspace and crate READMEs
- *(readme)* Add user-facing installation and usage instructions

## 0.1.3 - 2026-04-02 15:48:20Z

### 🐛 Bug Fixes

- Add version to browser-controller-types workspace dependency
- *(ci)* Upgrade checkout to v6, fix archive name for multi-binary upload

### ⚙️ Miscellaneous Tasks

- Add workspace Cargo.toml to cliff include_paths for all crates

## 0.1.2 - 2026-04-02 13:06:05Z

### 🚀 Features

- Implement browser-controller workspace with mediator, CLI, and extension
- *(types/mediator/cli/extension)* Add browser vendor and profile ID to instance
  output
- *(types/mediator/cli/extension)* Add event-stream subcommand
- *(types/mediator/cli/extension)* Add tabs pin/unpin and diagnostic logging
- *(types/cli/extension)* Add --strip-credentials to tabs open
- *(types/cli/extension)* Add TabStatusChanged event and fix Tab result display
- *(types/cli/extension)* Add tabs warmup subcommand
- *(types/cli/extension)* Add tabs mute/unmute subcommands
- *(cli/mediator/extension)* Add Chrome/Chromium support
- *(cross-platform)* Add macOS and Windows support
- *(extension)* Add package-extension.sh to build .xpi and .zip archives
- *(release)* Update extension manifest version and package extension
- *(release)* Add workspace release tag and update GitHub release workflow

### 🐛 Bug Fixes

- *(extension)* Declare both service_worker and scripts for cross-browser MV3
- *(cross-platform)* Eliminate unused-variable warnings on Windows cross-build
- *(mediator)* Keep socket guard alive for full duration of run()
- *(release)* Bump workspace version once instead of once per crate
- *(cli)* Set metadata.deb.name to match cargo package name

### 🚜 Refactor

- *(workspace)* Rename crate dirs to full names, add per-crate release tooling

### 📚 Documentation

- *(readme)* Add extension loading instructions and manifest warning note

### ⚙️ Miscellaneous Tasks

- *(init)* Initial commit with cargo-generate output
- *(release)* Release new version
- Enable publishing and improve keywords/categories for all crates
- Fix exclude lists for crates.io publishing
- *(types)* Sort Cargo.toml fields via cargo-sort
- Add LICENSE files, per-crate READMEs, fix mediator description

## 0.1.0

Initial Release
