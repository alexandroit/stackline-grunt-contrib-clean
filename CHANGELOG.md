# Stackline changes

## 1.0.3

- The `clean` task removes paths with Node.js built-ins (`fs.rm`, falling back to `fs.rmdir`/`fs.unlink` before Node.js 14.14) instead of `rimraf` 2, so consumer installs no longer pull the vulnerable `glob` 7 (CVE-2026-144291). Grunt still expands the task patterns first; each resulting path is removed literally.
- Development and build dependencies moved to fixed releases reported by `npm audit`.
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 4).

## 1.0.0

- Scoped maintenance fork preserving runtime task files, dependency ranges, API and engines.
- Retained every upstream functional test assertion; modernized the test runner and removed obsolete lint/release dependencies.
- Added exact packed-consumer tests, audited CI, CodeQL, provenance and immutable artifact releases.
