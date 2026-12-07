## 1.25.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.
- The number of open items now shows as a badge beside the widget title.
- The carousel and tile images have a refreshed look.
- The Portuguese translations now use European Portuguese.

## 1.24.0 - September 10, 2026

### Added
- Bloom Groups can now be used as the audience of a category or content item, and count towards the calculated audience size.
- The account age range that limits an item to new employees can now be overridden per item, using an explicit toggle.
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- The contributor content list now uses the standard Bloom content list, so columns, sorting and manual ordering behave the same as in the other widgets.
- The item editing dialog has been reorganised, with audience settings grouped into their own section.
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Assorted fixes and visual polish across the content management dialogs.
- The warning that an audience size may count people twice now appears only when the figure really is an approximation. It used to show whenever more than one group was picked, even though overlapping members are deduplicated.
- Links now open in an isolated tab, and only ordinary web addresses are opened.

## 1.23.0 - August 10, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations
- Website url for Admin Center

## 1.22.0 - April 22, 2026

### Changed
- Hyperlinks to SharePoint pages and documents in the rich content now open in new tab/window

## 1.21.0 - March 13, 2026

### Changed
- It&#x27;s now possible to change the Call to action label (default &quot;Get started&quot;)
- It&#x27;s now possible to hide items that have been scheduled for later publication
- The UI for marking an item as read/completed has been improved

## 1.20.0 - November 27, 2025

### Fixed
- Initializing the widget is now possible even when standard group &quot;Everyone Except External Users&quot; isn&#x27;t present with the most common login name &#x60;c:0-.f|rolemanager|spo-grid-all-users/{tenantId}&#x60;

## 1.19.0 - October 24, 2025

### Changed
- Improve UI for admin configuration dialog
- Improve UI for Manage Content dialog

### Fixed
- Fix crash when removing audience from an Inform item

## 1.18.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.17.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.16.0 - June 04, 2025

### Fixed
- Exception handling didn&#x27;t take place in all possible scenarios.

## 1.15.0 - March 26, 2025

### Changed
- Increased maximum widget width from 2 to 6 columns
- Improved UI for tooltips

### Fixed
- Increased resolution for auto-generated thumbnail images

## 1.14.0 - March 05, 2025

### Fixed
- An issue where the rich text editor logic conflicted with other rich text editors in Ichicraft Boards

## 1.13.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language
- Person detail cards added to user picker controls used in widget settings

### Changed
- Various under-the-hood performance updates 

### Fixed
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.12.0 - December 16, 2024

### Added
- Badge count when the widget is used as a buddy in the new Buddy Bar
- New Checklist layout (also includes upcoming items)
- Custom icon for content items
- Custom introduction text (only in Checklist layout)
- Custom completion text (shown when the user has completed all their items)

### Changed
- Improved UI for News layout

## 1.11.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.10.0 - May 15, 2024

### Added
- Rich text functionality to item description

### Fixed
- An issue where embedding an Excel document would not work

## 1.9.0 - March 27, 2024

### Fixed
- An issue where, after restoring a backup of Ichicraft Boards in a site with a different default language than the source site, an error occurs in the widget when editing existing content of which titles were not already available in the new language

## 1.8.0 - March 26, 2024

### Fixed
- An issue where storing items that don&#x27;t have a publication date (and don&#x27;t require one) caused an error when trying to save

## 1.7.0 - March 22, 2024

### Changed
- Upgraded Fluent UI 8 dependency to match version used by Boards Core

## 1.6.0 - February 14, 2024

### Fixed
- A bug where, after installing with the Complete or Essential configuration or after importing a previously created back-up, issues could occur when adding new items

## 1.5.0 - February 08, 2024

### Changed
- Improved translations (FR)

## 1.4.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.3.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.2.0 - November 30, 2023

### Fixed
- An issue where the carousel didn&#x27;t always proceed to the right slide
- An issue where missing content translations could cause an error

### Changed
- Optimization of widget script bundle size

## 1.1.0 - November 22, 2023

###Added
- Support for import/export feature

## 1.0.0 - August 15, 2023

### Changed
- New visualization for carousel

## 0.5.0 - June 21, 2023

### Fixed
- An issue where, in an onboarding scenario, the widget could be removed by a user after all items were marked as complete, even though (unread) items are scheduled to be visible in the future.

## 0.4.0 - April 18, 2023

###Fixed
- An issue where items and categories could not be updated unless they used the age range feature

## 0.3.0 - April 13, 2023

### Added
- Podcasts item type
- Min and Max account age range filter
- FilePicker functionality to generate an embed code

### Changed
- Visual revamp (in line with News widget)
- Renamed  &#x27;Mark as read&#x27; functionality to &#x27;Mark as completed&#x27;

## 1.0.0 - April 15, 2022

Initial release 🚀