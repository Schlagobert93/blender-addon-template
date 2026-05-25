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

This add-on is free, forever. If it saves you time, a small contribution helps keep it maintained and updated:

| Platform | Link | Best for |
|---|---|---|
| Ko-fi | [ko-fi.com/schlaogs](https://ko-fi.com/schlaogs) | One-time tip or monthly |
| GitHub Sponsors | [github.com/sponsors/Schlagobert93](https://github.com/sponsors/Schlagobert93) | Recurring support + sponsor badge |

Every contribution directly funds new features and bug fixes — thank you.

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
