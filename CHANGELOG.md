# Changelog

Dated entries; the site has no versioned releases. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-12-02

### Fixed
- Opening a second consent link in the same browser tab now shows that link's forms instead of the previous ones. (#2)

## 2026-12-01

### Added
- A private forms page at /consent/ for clients to sign consent forms from a link Justina sends. It shows nothing without a valid link, is not linked from the site, and is hidden from search engines. The forms themselves live in the private `coach-consent` project.
