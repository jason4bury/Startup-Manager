# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with versions numbered
`<major>.<minor>` and a two-digit minor (v1.00, v1.01 ... v1.10) to match the release folder names.

## [Unreleased]

## [1.06] - 2026-12-28

### Added
- **F1** opens Help, like the other Home apps. The Help button says so when you point at it.

## [1.05] - 2026-12-27

### Changed
- **Help** has a new look, like Download Queue Board's: buttons along the top for each topic (Getting started, The list, Turning on and off and More), a big title for the page, headings in the app's colour, and lists with bullets and numbers so the steps are easier to follow. The wording is the same, just grouped into pages.

## [1.04] - 2026-12-26

### Changed
- Easier-to-see scrollbars in the light look: the scrollbar handle is darker, so it stands out from the page. The dark look is unchanged.

## [1.03] - 2026-12-26

### Changed
- **Help** is much fuller: it now goes through the top line, every column of the list, the colours, the note under the list, every button and the Look setting.
- Tidied the code: the few places where the app deliberately lets a small problem pass (for example when Windows has no light/dark setting to read) now say why. Nothing you see changes.

## [1.02] - 2026-12-25

### Added
- **Clear** button beside the search box (Esc does the same).

## [1.01] - 2026-12-07

### Fixed
- The taskbar and title bar icon is sharp and full size: Windows now gets every size of the icon, not just the small one.

## [1.00] - 2026-11-21
First release.

### Added
- **One list** of what starts with Windows: Run entries for you and for all users (64-bit and 32-bit),
  the two Startup folders, and scheduled tasks that run at sign-in or start-up (not Windows' own),
  with each program's name, publisher, source and command.
- **Turn off / Turn on** through Windows' StartupApproved settings, as Task Manager does: nothing is
  deleted, and everything can be turned on again. All-users items and tasks ask for administrator
  rights.
- **Think twice**: security software and device drivers are marked and confirmed before turning off;
  entries whose program is missing are marked in red.
- Search, Open file location, Refresh (F5), light, dark and auto looks, Help and an About box.
  Listed in the Home Launcher's Utilities tab.
