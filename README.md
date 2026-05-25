# Addon Name

> One-line description of what this add-on does.

[![GitHub release](https://img.shields.io/github/v/release/schlaogs/ADDON_NAME)](https://github.com/schlaogs/ADDON_NAME/releases/latest)
[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)

## Features

- Feature 1
- Feature 2

## Requirements

- Blender 4.0 or later

## Installation

1. Download the latest `.zip` from [Releases](https://github.com/schlaogs/ADDON_NAME/releases/latest).
2. In Blender: **Edit → Preferences → Add-ons → Install…**
3. Select the downloaded `.zip` and click **Install Add-on**.
4. Enable the add-on by ticking the checkbox next to its name.

## Usage

_TODO: short usage instructions or link to docs._

## Support Development

If this add-on saves you time, consider supporting its development:

<!-- DONATION_LINKS_PLACEHOLDER -->
<!-- Replace with actual donation URLs once confirmed with DevRel (see SCH-4) -->
- [Support on Ko-fi](https://ko-fi.com/PLACEHOLDER)
- [GitHub Sponsors](https://github.com/sponsors/schlaogs)

## Release Flow

This repo uses GitHub Actions to automate releases:

1. Merge all changes to `main`.
2. Create and push a semver tag: `git tag v1.2.3 && git push origin v1.2.3`
3. CI packages a `.zip` and attaches it to a new GitHub Release automatically.
4. The release notes are auto-generated from commit messages.

Users install directly from the release `.zip` — no manual packaging needed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-2.0-or-later — see [LICENSE](LICENSE).
