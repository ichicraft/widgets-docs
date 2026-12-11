## 1.20.0 - December 11, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.
- The Portuguese translations now use European Portuguese.

### Fixed
- The links in the info tips of a search scope's Connection ID, Query template and Refinement filters settings now open their page instead of showing as plain text.

## 1.19.0 - September 29, 2026

### Fixed
- Copilot in search no longer waits 20 seconds before it loads the first time it is opened on a page, which mostly happened after clearing the browser cache.

## 1.18.0 - September 29, 2026

### Added
- You can ask Copilot about your search: from the search box, from a result, or from the buddy bar. The answer appears in a chat panel beside your results, so you keep the results you were looking at.
- The search dialog has its own Copilot page next to your searches, with recommended prompts to start from.
- Each result offers prompts that suit what it is. A file offers Summarize this file and Create an FAQ for this file; a Teams message offers Catch me up on this conversation; a person offers Who is this person and What does this person work on; sites, meetings and threads have their own.
- Recent prompts are kept, so you can pick up a question you asked before.
- A new Search bar layout: a prominent search box on your board, with the results opening in a dialog. It has a switch between search and Copilot, on phones too.
- The small search box in the buddy bar has the same switch between search and Copilot.
- The Searches layout has an Ask Copilot button in the widget header.
- A search widget of at least four by four board columns and rows shows the search dialog's content right in the widget.
- Administrators can decide whether users may change the default layout.
- Copilot follows the Copilot settings in the Bloom Intranet admin center and only appears for the people allowed to use it there. Administrators can point it at a custom agent instead of Microsoft's default, give an individual search scope its own agent, or switch it off for the widget.
- A Scroll to top button in the results list.
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- The search dialog reopens on its overview when it has one, instead of the first scope.
- On phones, the buddy bar shows its regular icon instead of the small search box, which was too cramped to use there.
- The small buddy search box keeps a fixed height and has rounded ends like the search bar.
- Results show placeholder rows while they load, instead of a spinner.
- The settings for search scopes, filters and sort options have a refreshed layout, in line with the other Bloom Intranet widgets.
- Dutch texts now address you informally and use consistent wording throughout.

### Fixed
- Links now open in an isolated tab, and only web, email, phone and Office app links are opened.
- The default search scopes and sort options are named in every language the widget supports, including Hungarian, Romanian and Chinese.

## 1.17.0 - August 25, 2026

### Added
- Bloom Groups can now be selected when configuring search scopes. The person filter keeps listing individual people only.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.16.0 - August 12, 2026

### Fixes
- Fix file icons sometimes not loading correctly

## 1.15.0 - August 10, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations

## 1.14.0 - July 17, 2026

### Added
- Hero-style central search box rendering for new Hero theme layout

### Changed
- Central search box on Mobile now reuses the default buddy rendering, making it more consistent with the buddy bar

## 1.13.0 - March 24, 2026

### Changed
- Used new caching framework for better performance, reliability and loading speed

## 1.12.0 - November 28, 2025

### Fixed 
- The search modal dialog no longer continues to open when navigating to other boards after doing a search through the SharePoint search bar

## 1.11.0 - October 27, 2025

### Fixed
- A missing required API permission to search for external items has been added
- Icons used by Azure DevOps have been restored

## 1.10.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.9.0 - September 12, 2025

### Added
- Saved searches, allowing users to quickly repeat previous searches

### Changed
- Replaced the **“History”** layout with **“Searches”**
- Improved UI of the search dialog
- Monitoring services now support tracking on the &#x60;ichicraft.com&#x60; domain

### Fixed
- Resolved an issue where the search dialog opened when switching boards if used as a SharePoint Search Center


## 1.8.0 - July 14, 2025

### Added
- URL-based query support for central search bar

### Changed
- Added some details to required API permissions needed to run the widget

## 1.7.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.6.0 - May 19, 2025

### Fixed
- The widget should no longer crash when deselecting data sources in the configuration panel

## 1.5.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language
- Person detail cards added to user picker controls used in widget settings

### Changed
- Use native SharePoint people card fly-out in favor of MGT card to reduce JavaScript bundle size
- Various under-the-hood performance updates 

### Fixed
- An issue where in rare cases, the widget could fail rendering when no tab was selected
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.4.0 - December 16, 2024

### Added
- Custom sort options
- File Type filter for file scopes
- Add Manage Access option for files

### Changed
- Improve Share dialog for files

## 1.3.0 - October 09, 2024

### Updated
- Some internals

## 1.2.0 - September 19, 2024

### Added
- A new [SP.CurrentLanguage] token to be used in query templates, which will be replaced by the user&#x27;s current UI language in SharePoint.

### Changed
- Improved some tooltips with links to documentation
- Improved News scope template.  Now sorted from new to old, and localized articles are filtered based on the user&#x27;s language.

### Fixed
- Acronyms not showing up in the promoted results
- Wildcard Search toggle not working
- Custom sort order not working


## 1.1.0 - September 10, 2024

### Fixed
- An issue where a certain API permission wasn&#x27;t requested during installation
- An issue where in some scenarios, date formatting caused a fatal exception
- Some UI issues in dark mode

## 1.0.0 - September 07, 2024

Initial release 🚀