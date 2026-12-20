---
name: update-mac-perl-versions
description: Update mac-perl-versions.json with the Apple perl project
  tag and Perl interpreter versions that shipped in new macOS releases.
  Use this whenever the user asks to update, refresh, check, or add
  recent macOS releases to the mac-perl-versions data, asks which perl
  a macOS version ships, or mentions a new macOS release (e.g. "Tahoe
  26.5 is out") in this repo, even if they don't say "skill" or "JSON".
---

# Update mac-perl-versions.json for new macOS releases

The data maps Apple's `perl` open-source project tags (e.g.
`perl-169`) to the macOS releases that shipped them. Get the mapping
from Apple's published source distributions, not from memory or
release notes. Guessed tags have been wrong before: 15.2 was filed
under perl-163 when it shipped perl-165.61.2.

## 1. Find where the data stops

Read `mac-perl-versions.json`. Note the last `os_versions` entry and
the last perl tag. Re-check the last two existing entries too, since
the newest one may have been guessed.

## 2. List the macOS releases Apple has published

https://opensource.apple.com/releases/ renders with JavaScript, so a
plain fetch shows "Loading Releases..". Open it in a real browser.
Each release has a "View Release" link to a tag in
`apple-oss-distributions/distribution-macOS`.

Tag names encode the version without dots:

| tag         | macOS   |
| ----------- | ------- |
| macos-153   | 15.3    |
| macos-260   | 26.0    |
| macos-1201  | 12.0.1  |
| macos-10156 | 10.15.6 |

Apple publishes x.y releases, not every x.y.z update, which matches
how the JSON lists versions. A release missing from that page (e.g.
15.7) has no published source yet: leave it out and tell the user.

## 3. Map each release to a perl tag

Each distribution tag pins `perl` as a git submodule. Get the pinned
commit:

    https://api.github.com/repos/apple-oss-distributions/distribution-macOS/contents/perl?ref=macos-NNN

Its `sha` field is the perl commit. Match it against the `commit.sha`
of the perl repo's tags:

    https://api.github.com/repos/apple-oss-distributions/perl/tags?per_page=100

In the desktop app's built-in browser, `fetch()` from page JavaScript
fails. Navigate the tab to each API URL and read
`JSON.parse(document.body.innerText)`. Batch the navigations. `gh api`
works too, if the user allows shell commands. Unauthenticated GitHub
API calls are limited to 60 an hour, which is plenty.

## 4. Find the Perl versions in each new tag

    https://api.github.com/repos/apple-oss-distributions/perl/contents?ref=perl-NNN

The top-level directories (`5.30`, `5.34`, ...) are the shipped
perls. Get the point release from the tarball name inside each one
(e.g. `5.34/perl-5.34.1.tar.gz`):

    https://api.github.com/repos/apple-oss-distributions/perl/contents/5.34?ref=perl-NNN

Get `default` from the `DEFAULT` line in the tag's Makefile.inc:

    https://raw.githubusercontent.com/apple-oss-distributions/perl/perl-NNN/Platforms/MacOSX/Makefile.inc

Keep `arch` from the previous entry. Say you didn't check the binaries
with `lipo`, and note any release that drops Intel.

## 5. Propose the diff before editing

Group consecutive releases that share a tag into one entry, keyed by
the tag, in release order. Copy the shape of existing entries:

- `os` is "macOS"; `name` is the marketing name (Sequoia, Tahoe, ...)
- `source` is `https://github.com/apple-oss-distributions/perl/tree/<tag>`
- fields are indented with tabs, two tabs deep; match the file exactly
- bump `_version` to today's date as `YYYYMMDD.001`, or the next
  `.NNN` if today's date is already there

Show the user a table of macOS version to perl tag, then the unified
diff, and say what you verified and what you didn't. Apply it only
when they say so. After editing, read `git diff` to check that the
commas and braces between entries are right. Then ask the user to run
`jq empty mac-perl-versions.json` to check that it parses. Nothing
checks the data against `rx.yml` automatically.
