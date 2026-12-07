## 1.19.0 - December 07, 2026

### Changed
- Followed sites are now managed from a Manage followed sites button in the widget header, which opens a panel instead of the settings.
- Changing the board's theme now updates the widget without reloading it.
- The carousel has a refreshed look.
- The Portuguese translations now use European Portuguese.

## 1.18.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Links now open in an isolated tab, and only ordinary web addresses are opened.

## 1.17.0 - August 25, 2026

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.16.0 - August 10, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations
- Website url for Admin Center

### Changed
- Improved UI

## 1.15.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.14.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.13.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language

### Changed
- Various under-the-hood performance updates 

## 1.12.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.11.0 - July 25, 2024

### Fixed
- Following and unfollowing now use a new API, hopefully making it more robust

### Changed
- Sites now open in a new tab again instead of in a modal dialog. We reverted this behavior due to issues with opening a team site in the dialog where the left navigation won&#x27;t render.

## 1.10.0 - July 09, 2024

### Added
- User settings panel where users can find more sites to follow, or unfollow sites
- Carousel layout when widget is 1 row tall
- Ability to resize widget over multiple columns

### Changed
- Followed sites are now opened in a dialog (with the option to open them in a new tab)
- UI improvements

## 1.9.0 - March 22, 2024

### Changed
- Upgraded Fluent UI 8 dependency to match version used by Boards Core.

## 1.8.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.7.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.6.0 - November 30, 2023

### Changed
- Optimization of widget script bundle size

## 1.5.0 - August 24, 2022

### Fixed
- A minor issue where an invalid label was rendered in case something went wrong in getting a user&#x27;s sites

## 1.4.0 - May 17, 2022

### Fixed
- An issue where the widget would fail if updated Graph permissions weren&#x27;t set yet

## 1.3.0 - May 17, 2022

### Changed
- Introduced a refresh button to load fresh list of followed sites
- Included a clean-up script to fix issues with old site titles and deleted sites showing up in the list

## 1.2.0 - October 07, 2021

### Changed
- `37%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.0.0 - January 29, 2020
Initial release 🚀