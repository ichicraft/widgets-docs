## 1.34.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.

## 1.33.0 - November 06, 2026

### Changed
- The admin settings now point to the Bloom Guide for how to make birthdays searchable in SharePoint, instead of an outdated PDF. Select the book icon at the top of the dialog to open it.
- The Portuguese translations now use European Portuguese.

### Fixes
- The **Change birthday** link in the "You have not set your birthday yet" message works again.

## 1.32.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Changing your birthday no longer empties the birthday list for the rest of the day.
- A birthday change that fails now reports an error instead of closing as if it saved.

## 1.31.0 - August 25, 2026

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.30.0 - August 06, 2026

### Added
- Add Hungarian, Romanian and Simplified Chinese language support

### Changed
- Improved UI

## 1.29.0 - June 21, 2026

### Fixed
- Navigating away from the page no longer causes running requests to fail
- Using the refresh button from the context menu should no longer cause the widget to crash

### Changed
- Updated dependency to mitigate potential vulnerability in lodash.
- Used new caching framework for better performance, reliability and loading speed

## 1.27.0 - March 13, 2026

### Changed
- The widget now displays a confirmation message after sending a birthday wish via email or Teams chat
- The birthday wish fly-out no longer closes when the cursor moves outside of it

## 1.26.0 - September 24, 2025

### Fixed
- An issue where birthdays close to the current user&#x27;s birthday were not being loaded

## 1.24.0 - September 23, 2025

### Fixed
- Dismissing the missing birthday warning now stays dismissed after browser refresh
- The warning message for a missing birthday is now positioned correctly on top of other content

## 1.21.0 - September 18, 2025

### Fixed
- Fix birthdays automatically set to january 1st

## 1.20.0 - September 11, 2025

### Fixed
- Caching now works correctly so widget shows data quickly

### Fixed
- Legacy configurations/installations of this widget should now work correctly again
- Padding on legacy lists is consistent again

## 1.18.0 - September 10, 2025

### Added
- More efficient way of retrieving birthdays from the API, using a sortable managed property (enable via Admin Config)  
- Option to change the managed property used for retrieving birthdays
- Responsive birthday display with support for multiple columns
- Confetti animation when there’s a birthday today

### Changed
- The **‘Previous’** birthdays tab has been renamed to **‘Recent’**
- General UI improvements


## 1.17.0 - July 14, 2025

### Added
- Added the ability to force a refresh of loaded birthdays, bypassing any cached data
- Users can now update their birthday at any time, even if one is already set

## 1.16.0 - July 09, 2025

### Changed
- Added some details to required API permissions needed to run the widget

## 1.15.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.14.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language

### Changed
- Use native SharePoint people card fly-out in favor of MGT card to reduce JavaScript bundle size
- Widget can now be resized to span up to 6 columns instead of 2
- Various under-the-hood performance updates 

## 1.13.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.12.0 - March 21, 2024

### Changed
- Upgraded Fluent UI 8 dependency to match version used by Boards Core.

## 1.11.0 - February 08, 2024

### Changed
- Improved translations (FR)

## 1.10.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.9.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic
- Upgrade to Graph Toolkit V3

## 1.8.0 - November 30, 2023

### Changed
- Optimization of widget script bundle size

## 1.7.0 - September 09, 2023

### Fixed
- An issue that occurs in a situation where users&#x27; login names aren&#x27;t identical to their primary e-mail addresses

## 1.6.0 - December 19, 2022

### Fixed
- An issue where in some cases a user couldn&#x27;t update his/her birthday

## 1.5.0 - December 07, 2022

### Added
- Flyout cards with personal information of a user
- Ability to directly congratulate someone having a birthday using Teams chat or e-mail
- Ability to update your own birthday
- Better support for small factor widget (horizontal rendering)

### Changed
- Completely refactored widget code
- Updated visual elements in widget with more focus for birthday user

## 1.4.0 - March 18, 2022

### Fixed
- An issue where the date was sometimes falsely displayed one day too early

### Changed
- Changed necessary API Permission scope to a lower level

## 1.3.0 - October 07, 2021

### Changed
- `65%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.2.0 - March 23, 2021

### Fixed
- Bug where timezones weren&#x27;t taken into consideration correctly in displaying birthdays

## 1.0.0 - January 29, 2020
Initial release 🚀