# Changelog

All notable changes to `pohunekd/plugin-cline` are recorded here.

## 0.2.1

- The supported Cline range is now `[3.0.74, 4.0.0)`: every later 3.x release
  is admitted without a package update and `4.0.0` is refused, instead of the
  open-ended range above `3.0.74` that admitted every later release including
  4.x. The descriptor states the rule, drops the now-unused
  `version-probe-open-range-v1` requirement, and the version-probe test reads
  the next major as refused (Refs zajca/pohunek#2825).
- `.github/workflows/release.yml` pins the reusable `plugin-release.yml` and
  its `core-tag` to core v0.46.1 (was v0.45.0).

## 0.2.0

- Initial release of the Cline CLI runtime plugin (`pohunek.runtime.cline`
  0.2.0, released as v0.2.0 on 2026-11-26), with an open-ended version range
  above Cline 3.0.74.
