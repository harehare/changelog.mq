<h1 align="center">changelog.mq</h1>

A [Keep a Changelog](https://keepachangelog.com/) parser and serializer implemented as an [mq](https://github.com/harehare/mq) module.

## Features

- Parse `CHANGELOG.md` files into structured dictionaries
- Serialize structured data back to Keep a Changelog format
- Access versions, dates, and categorized entries (Added, Fixed, Changed, etc.)
- Preserves version order
- Handles `[Unreleased]` sections (no date)

## Installation

Copy `changelog.mq` to your mq module directory:

```sh
cp changelog.mq ~/.mq/
```

### HTTP Import (no local installation needed)

If `mq` was built with the `http-import` feature, you can import directly from GitHub without any local setup. This requires the `--allow-http-import` flag, which is disabled by default:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/changelog.mq" | changelog::changelog_parse(.)' CHANGELOG.md
```

Pin to a specific release with `@vX.Y.Z`:

```sh
mq --allow-http-import -I raw 'import "github.com/harehare/changelog.mq@v1.0.0" | changelog::changelog_parse(.)' CHANGELOG.md
```

## Usage

```sh
mq -I raw 'import "changelog" | changelog::changelog_parse(.)' CHANGELOG.md
```

## API

### `changelog_parse(input)`

Parses a Keep a Changelog Markdown string. Returns:

```
{
  title: string,
  versions: [
    {
      version: string,       # e.g. "1.2.0" or "Unreleased"
      date: string | None,   # e.g. "2025-03-01"
      sections: {
        "Added": [string],
        "Fixed": [string],
        ...
      }
    }
  ]
}
```

### `changelog_stringify(data)`

Serializes changelog data back to Keep a Changelog Markdown format.

### `changelog_latest(data)`

Returns the first (latest) version object, or `None` if there are no versions.

### `changelog_versions(data)`

Returns an array of version strings in document order.

### `changelog_entries(version, section_type)`

Returns an array of entry strings for the given section type (e.g. `"Added"`, `"Fixed"`) within a version object. Returns `[]` if the section is absent.

### `changelog_has_version(data, ver)`

Returns `true` if the changelog contains a version matching the given string.

## Example

Given `CHANGELOG.md`:

```markdown
# Changelog

## [Unreleased]

### Added
- New API endpoint

## [1.2.0] - 2025-03-01

### Added
- Dark mode support

### Fixed
- Login redirect bug
```

```sh
# Get the latest version string
mq -I raw '
  import "changelog"
  | changelog::changelog_latest(changelog::changelog_parse(.))["version"]
' CHANGELOG.md
# => "Unreleased"

# List all versions
mq -I raw '
  import "changelog"
  | changelog::changelog_versions(changelog::changelog_parse(.))
' CHANGELOG.md
# => ["Unreleased", "1.2.0"]

# Get "Added" entries from 1.2.0
mq -I raw '
  import "changelog"
  | let data = changelog::changelog_parse(.)
  | let v = data["versions"][1]
  | changelog::changelog_entries(v, "Added")
' CHANGELOG.md
# => ["Dark mode support"]

# Check if a version exists
mq -I raw '
  import "changelog"
  | changelog::changelog_has_version(changelog::changelog_parse(.), "1.2.0")
' CHANGELOG.md
# => true
```

## Compatibility

Requires [mq](https://github.com/harehare/mq) v0.5 or later.

## License

MIT
