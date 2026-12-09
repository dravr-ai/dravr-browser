# Changelog

## [4.0.0] — 2026-12-09

### Added

- feat(deps)!: move onto dravr-tronc 9.0.0 and join the tronc bump lane


## [3.0.1] — 2026-12-04

### Fixed

- fix(package): ship only the library, licences and docs to crates.io
- fix(deps): run cargo deny on every push and weekly


## [3.0.0] — 2026-11-25

### Other

- build(deps)!: move dravr-tronc to 8.0.0


## [2.0.0] — 2026-11-22

### Added

- feat(dates)!: public date fields are dravr_tronc::dates types


## [1.0.0] — 2026-10-29

### Added

- feat(launch): expose the effective launch user agent
- feat(session): capture the browser's full cookie jar with expiry

### Other

- build(cargo): declare rust-version, the fleet pin
- build(cargo): name the features of every optional dependency


### Breaking

- `CookieData` has a new public field, `expires: Option<f64>`: the cookie's
  expiry in seconds since the Unix epoch as CDP reports it, `None` for a
  session cookie. A struct literal naming every field must add it
  (`expires: None` keeps the old meaning). Serialized sessions are unaffected
  both ways: a stored cookie without the field reads back as `None`, and a
  session cookie writes no `expires` key.

### Added

- `capture_browser_session(&Browser)`: captures the browser context's whole
  cookie jar through CDP `Storage.getCookies`, every host included.
  `capture_session(&Page)` stays page-scoped (`Network.getCookies` for the
  page's URL and its frames) and leaves out cookies set on another host of the
  same login, such as an SSO domain.
- `inject_cookies` sets each cookie's expiry when it has one, so a persistent
  cookie stays persistent in the browser it is replayed into.
- `BrowserLaunchConfig::effective_user_agent()`: the `User-Agent` Chrome is
  launched with (the configured one, else the platform default), so a client
  replaying a captured session can present the same browser.
