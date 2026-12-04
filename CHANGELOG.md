# SvgSecurityCheck Changelog

> Tagged releases roll up every change since the previous tag. Versions bundled with
> CMS Builder are marked on their sections. Error codes are never renamed once released,
> so code that switches on `$violation->code` needs no changes between versions.

## [1.0.2] - 2026-12-04

> **Bundled with CMS Builder v4.0.0**

Closes two ways a crafted file could pass the check. No file from a design tool is affected.

### Security

- **A DOCTYPE at the end of the first 64 KB is read in full.** A file padded so that its
  DOCTYPE started there was accepted with the DOCTYPE unchecked, and what it declared could
  run script when the file was opened by its URL. It now rejects with `doctype-not-allowed`
  or `malformed-xml`.
- **An element inside `<style>` rejects with `css-not-allowed`.** Browsers skip the text
  inside such an element, so it could hide an `@import` or an outside `url()` from the check.

### Minor

- A root tag that starts after 64 KB of whitespace rejects with `malformed-xml`, as it
  already did after 64 KB of comments.

## [1.0.1] - 2026-11-30

First release; this section covers 1.0.0 and 1.0.1. SvgSecurityCheck checks an uploaded
SVG file and rejects it if it could run script, load an outside resource, or hang a
renderer. It never rewrites the file. The [README](README.md) says what it blocks and what
it does not check.

### Added

- **`SvgSecurityCheck::checkFile($path)`, `checkString($svg)` and `rules()`.** Nothing throws
  for a bad file; a missing path is a `file-unreadable` rejection.
- **`Result` with `ok` and `errors`, `Violation` with `code`, `detail`, `template` and
  `message`.** One error per distinct problem, at most 50. `Violation::TEMPLATES` holds
  every message template for translation.
- **One error code per rule**, listed with its fix in [docs/errors.md](docs/errors.md).
  Codes are stable from this release on.
- **Size limits as public static properties** (`SvgSecurityCheck::$maxExpandedElements` and
  the others in [docs/ai-reference.md](docs/ai-reference.md#limits)). The rules themselves
  have no options.

### Requirements

- PHP 8.1+, `ext-xmlreader`, `ext-libxml`. No other dependencies. Without `ext-xmlreader`,
  `checkFile()` and `checkString()` throw a `RuntimeException` that names it.
