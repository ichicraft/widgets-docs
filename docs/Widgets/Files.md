## 1.42.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.

## 1.41.0 - November 09, 2026

### Changed
- The Portuguese translation now uses European Portuguese throughout, and several mistranslated labels are corrected.
- The team picker in the tab settings shows each team's picture, or its initials when it has none.

### Fixed
- Uploading a template from your computer no longer rejects supported file types such as .dotx with an unsupported file type message.
- The links to the OData and KQL documentation in the filter and query template tooltips are clickable again instead of showing as plain text.
- A question asked in the Copilot chat before the chat has finished loading is no longer lost.
- Asking Copilot about a file whose name contains a word in square brackets now sends the question.
- The new chat button in the Copilot chat stays disabled until the chat is ready.

## 1.40.0 - September 29, 2026

### Fixed
- Ask Copilot on a file no longer waits 20 seconds before the chat loads the first time it is opened on a page, which mostly happened after clearing the browser cache.

## 1.39.0 - September 28, 2026

### Added
- Ask Copilot about a file from its menu. The chat opens in a dialog with a preview of the file beside it, and offers prompts to summarize the file or create an FAQ.
- Copilot follows the Copilot settings in the Bloom Intranet admin center and only appears for the people allowed to use it there. Administrators can switch it off for the widget and write its default prompts, and each tab can add prompts of its own and choose whether the defaults are included.
- Deleting a tab, column, filter or template now asks for confirmation first.

### Changed
- The lists of tabs, columns, filters and templates in the settings, and their edit dialogs, have a refreshed look. Edit, duplicate and delete now sit together in each item's menu.
- The Add files tab can be removed straight from the list of tabs, which switches off the Add file menu as a tab.

## 1.38.0 - September 11, 2026

### Fixed
- "Open in app" opens Word, Excel, PowerPoint, Visio and OneNote files in the desktop app again. Since 1.37.0 the option did nothing when clicked.

## 1.37.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- File and site links now open in an isolated tab, and only ordinary web addresses are opened.
- Counts are shown correctly again in Polish 🇵🇱 and Romanian 🇷🇴.

## 1.36.0 - August 25, 2026

### Added
- Bloom Groups can now be selected in the widget's people and group pickers. The person filter keeps listing individual people only.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.35.0 - August 11, 2026

### Fixes
- Fix file icons not always loading properly

## 1.34.0 - August 07, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations
- Website url for Admin Center

## 1.33.0 - March 24, 2026

### Changed
- Used new caching framework for better performance, reliability and loading speed
- Improved readability of active filters

## 1.32.0 - October 15, 2025

### Fixed
- The widget now requires the latest and correct API permissions to be granted

## 1.31.0 - October 08, 2025

### Fixed
- Fix tab becoming empty when interacting with a file from within a folder in the OneDrive Favorites tab

## 1.30.0 - October 03, 2025

### Changed
- Widget now uses centrally provided logging tools

## 1.29.0 - October 03, 2025

### Fixed
- Widget should no longer cause an unexpected exception when parsing older configurations

## 1.28.0 - October 02, 2025

### Added
- Tabs scoped to a specific Drive or Folder
- Shortcut to save your current selected location as a new tab
- Warning message when required metadata has not been filled in yet (when creating a new file)
- Context menu for Teams, including an option to Open in Teams
- Followed Sites (Favorites) scope for SharePoint source
- Toggle to select all sites, for SharePoint source
- Advanced search filter for Hierarchical structure layout

### Changed
- Clicking on the current tab (in the widget header) now refreshes the tab
- When filtering files from within a selected folder, flat search is now scoped within that folder (instead of the tab&#x27;s full scope)
- Sites are now displayed with their url as subtext
- Drives are now displayed with a link to their site as subtext (in SharePoint source)
- Improved Teams picker component
- Improved UI

### Fixed
- Templates not available to select from Add File menu
- Default content type not assigned when creating a new file
- Template file generation not working when there is a special character (e.g. &amp;) in the folder name
- Aggregation filters not working when filtering from a Hierarchical tab
- Filter button in widget header already visible even when no file location has been selected

## 1.27.0 - July 29, 2025

### Fixed
- Loading templates no longer causes an exception when no templates are available

## 1.26.0 - July 28, 2025

### Added  
- Custom columns can now be rendered in file lists  
- Sites and drives now include a context menu with actions to open in a dialog, open in a new tab, or copy the link  
- File locations can now be opened in a dialog  
- Files can now be uploaded by dragging them directly onto the widget  

### Changed  
- The filter button now displays a badge when filters are active  
- Clamped column values (&#x60;...&#x60;) are now fully shown in a tooltip on hover  
- Improved UI of the **Tab Edit** dialog  

## 1.25.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.24.0 - May 19, 2025

### Added
- Support for selecting folders when choosing templates

### Changed
- Enhanced tooltip UI for better clarity and usability

## 1.23.0 - April 18, 2025

### Fixed
- Fix Favorite action for folders

## 1.22.0 - March 14, 2025

### Fixed
- The location picker in the &#x27;New Document&#x27; flow now correctly displays all sites a user has access to.
- Various issues affecting file previews for OneDrive-stored files have been resolved.
- OneDrive tabs now correctly display an icon.

### Changed
- Introduced a new site picker for selecting site collections in SharePoint tabs. This also resolves an issue where not all sites were available in larger environments.

## 1.21.0 - March 03, 2025

### Fixed
- An issue where the breadcrumb in the tab editor wasn&#x27;t always correct
- An issue where previewing OneDrive files didn&#x27;t work properly
- An issue where selecting multiple sites in the tab editor didn&#x27;t reflect correctly in the tab itself
- An issue where using Office templates to create files didn&#x27;t work well in Teams personal apps or root site collections

## 1.20.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language
- Person detail cards added to user picker controls used in widget settings

### Changed
- Various under-the-hood performance updates 

### Fixed
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.19.0 - January 14, 2025

### Fixed
- An issue where Office templates were not available in the Teams client, due to it being detected as a mobile platform.

## 1.18.0 - January 08, 2025

### Fixed
- An issue where the Sites.ReadWrite.All permission was expected by the Graph API, but not required by the widget
- An issue where the My Files context was opened when trying to create files from a OneDrive tab that wasn&#x27;t My OneDrive
- An issue where an undefined error would occur when a tab was missing oneDriveSettings

## 1.17.0 - December 16, 2024

### Added
- Ability to select a Drive while browsing files (instead of always browsing the root drive)
- Ability to create new files
  - Create file based on admin-defined Office templates
  - New folder
  - Upload file
- New location picker dialog to choose a file location
- Additional menu options for files
  - Copy link
  - Manage access
  - Favorite / Unfavorite
  - Delete
  - Rename
  - Move to
  - Copy to
  - Details
- Improved filter system
  - Choose which filters to show in a tab
  - Custom Aggregation filters
- Query template support for &#x27;Flat list&#x27; tabs
- Context menu support for Folders

### Changed
- Improved tab UI
- Improved Share dialog

## 1.16.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.15.0 - June 17, 2024

### Fixed
- Opening files from within Teams no longer goes through the browser

### Added
- File preview option for Excel files

### Changed
- UI improvements
- Use new url dialog for file previews
- Improve error handling when user is missing needed M365 licenses

### Fixed
- &#x27;Open in Teams&#x27; url not working anymore

## 1.13.0 - March 21, 2024

### Changed
- Upgraded Fluent UI 8 dependency to match version used by Boards Core
- Small UI fixes

## 1.12.0 - February 08, 2024

### Fixed
- A bug where a user, trying load a Team or Site files tab without having proper permissions, got a generic error message without explaining what was wrong

### Changed
- Improved translations (FR)

## 1.11.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.10.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.9.0 - November 30, 2023

### Fixed
- A bug where using createdBy filter on Recent tab caused an error
- A bug where using either modifiedBy or createdBy filter, suggestions weren&#x27;t rendered correctly

### Changed
- Improved exception logging
- Optimization of widget script bundle size

## 1.8.0 - June 13, 2023

### Added
- A new preview option for files

### Fixed
- An issue where the Recent tab failed when a user no longer has access to one ore more files or to the sites these files are stored in
- An issue where Loop files that reside in a new hidden storage location can&#x27;t programmatically be accessed properly, resulting in an error
- An issue where only 10 items were visible in the default Favorites t

## 1.7.0 - April 13, 2023

### Fixed
- an issue where the file size of the widget bundle file was very large due to invalid sharing of external libraries

## 1.6.0 - December 19, 2022

### Added
- Fully customizable tabs
- Advanced filter capabilities
- Showing files not only from OneDrive but also from Teams &amp; SharePoint
- Different ways to open a file directly from the widget
- Flexible display options like column selection, (default) sorting, flat/hierarchy view, etc
- Sharing capabilities

### Changed
- Renamed: &quot;OneDrive Widget&quot; is now &quot;Files Widget&quot;

## 1.5.0 - October 07, 2021

### Changed
- `41%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.4.0 - June 30, 2021

### Fixed 
- An issue where a missing webDavUrl property can result in an exception in the widget

## 1.2.0 - June 30, 2021

### Changed
- Implementation of logging functionality
- Updates to Portuguese resources

## 1.0.0 - January 29, 2020
Initial release 🚀