## 1.35.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.
- The carousel and tile images have a refreshed look.
- The Portuguese translations now use European Portuguese.

## 1.34.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- The click behaviour settings call the product Bloom Intranet instead of Ichicraft Boards.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Events keep refreshing while a board stays open. Refreshing stopped after the first update, so the list could go stale until you reloaded the page.
- The See more link under the recently visited sites in the widget configuration can now be clicked.

## 1.33.0 - August 25, 2026

### Added
- Bloom Groups can now be selected in the widget's people and group pickers.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.32.0 - August 10, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations

### Changed
- Improved UI for admin & user config forms

## 1.31.0 - June 17, 2026

### Fixed
- Background process fetching Events shouldn&#x27;t continue running after user left the page.

## 1.30.0 - March 24, 2026

### Changed
- Used new caching framework for better performance, reliability and loading speed

## 1.29.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.28.0 - July 10, 2025

### Added
- Site labels can now be configured with custom colors on a per-site basis

### Fixed
- Corrected several incorrect German translations

## 1.27.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.26.0 - May 21, 2025

### Fixed
- The widget no longer incorrectly displays “no sites selected” when no events are available

## 1.25.0 - May 19, 2025

### Fixed
- Resolved an issue where the widget would render with an error if items couldn&#x27;t be stored in the browser cache

## 1.24.0 - March 25, 2025

### Changed
- Improved the loading of images from the stock gallery.
- Further enhanced item rendering, potentially resolving issues with missing or incorrect images.

## 1.23.0 - March 06, 2025

### Fixed
- Carousel not working when only an Events widget is placed on a board
- Event images not loading properly

## 1.22.0 - March 05, 2025

### Added
- Color slot support
- New color field for Overlay Text color

## 1.21.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language

### Changed
- Various under-the-hood performance updates 

### Fixed
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.20.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.19.0 - May 23, 2024

### Changed
- Followed sites are now cached for 15 minutes (instead of 24 hours)

## 1.18.0 - May 06, 2024

### Added
- CSS override class to style the site button

### Changed
- Minor UI improvements

## 1.17.0 - April 26, 2024

### Added
- An overview dialog to view all events in a list, accessible via the Show All button

### Changed
- Improved UI for dialogs and event items

## 1.16.0 - April 16, 2024

### Fixed
- Removed log to the developer console

## 1.15.0 - April 05, 2024

### Added
- The site title is now displayed together with the event details

## 1.14.0 - March 27, 2024

### Changed
- Completely revamped the widget to work more like the News widget
- Improved UI

## 1.13.0 - February 08, 2024

### Changed
- Improved translations (FR)

## 1.12.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.11.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.10.0 - November 30, 2023

### Changed
- Optimization of widget script bundle size

## 1.9.0 - December 15, 2022

### Changed
- Allow Shared Board owners to specify the sites that serve as news source for the widget

## 1.8.0 - September 27, 2022

### Fixed
- An issue where sorting wasn&#x27;t correct
- An issue where long event titles weren&#x27;t cropped correctly

### Changed
- Now loading events for 6 months ahead instead of 2

## 1.7.0 - September 16, 2022

### Added
- The same &quot;follow sites logic&quot; as in the News widget is now available in the Events widget too!

### Fixed
- An issue where following the root site collection returns events from all other site collections

## 0.1.0 - April 15, 2022

Initial release 🚀

## 1.6.0 - November 10, 2021

### Added
- Full support for <span style="color:white;background-color:black">&nbsp;dark&nbsp;</span> themes in MS Teams and SharePoint

## 1.5.0 - October 07, 2021

### Changed
- `87%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.4.0 - September 01, 2021

### Changed
- Improved query and search result sorting to always include only most relevant events

### Fixed
- A bug where upcoming events appeared to be missing in some cases where more than 100 items matched the search query
- A bug where events that were created over 2 months ago, were missing in the results

## 1.3.0 - March 12, 2021

### Added
- Support for Multi-Geo tenants

## 1.2.0 - February 22, 2021

### Changed
- Replaced automatic data refresh with manual refresh button
- Updates to Portuguese translations after review
- Improvements to exception handling and logging

## 1.0.0 - January 29, 2020
Initial release 🚀