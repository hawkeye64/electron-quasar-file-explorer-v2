<!--
Release drafting notes:
- Lead with changes users feel in the Electron file explorer: file browsing, previewing, navigation, platform support, install/update behavior, and app stability.
- Include docs, demo, build tooling, dependency, or release-process changes only when they affect app users or installers.
- Fixes should include the short commit id.
- Keep the summary short and concrete.
-->

# Electron Quasar File Explorer v3.x.x

Release date: YYYY-MM-DD

## Summary

Short user-facing summary of what changed for Electron Quasar File Explorer users.

## What's Changed

**Features:**

- `commitid` Describe new file browsing, preview, navigation, platform, install/update, or UI behavior.

**Fixes:**

- `commitid` Describe the bug, who it affected, and what now works correctly.

**Maintenance:**

- `commitid` Include only user-relevant maintenance, such as package prep, compatibility updates, or dependency updates that users may notice.

## Breaking Changes

- None.

## Compatibility

- Node.js: `^24.15.0 || >=26.0.0`
- pnpm: `>=11.5.0`
- Quasar: `2.36.0`
- Quasar App Vite target: `@quasar/app-vite@3.10.4`
- Electron packaged runtime: `44.12.2`
- Operating systems: Linux AppImage, macOS default target, Windows NSIS

## Installation

This repository does not automatically attach application binaries to releases.
Check out the release tag, install both dependency trees, and run `pnpm build`
to create the package for your platform under `dist/electron`.

## Documentation

- Repository: https://github.com/hawkeye64/electron-quasar-file-explorer-v2

## Full Changelog

https://github.com/hawkeye64/electron-quasar-file-explorer-v2/compare/PREVIOUS_TAG...CURRENT_TAG

## Donations

If Electron Quasar File Explorer is useful in your workflow and you want to support ongoing maintenance:

- GitHub Sponsors: https://github.com/sponsors/hawkeye64
- PayPal: https://paypal.me/hawkeye64
