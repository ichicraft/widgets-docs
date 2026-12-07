## 1.89.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.

## 1.88.0 - October 14, 2026

### Changed
- Copilot in Power BI reports no longer depends on the Copilot integration in the Admin center. A report's Enable Copilot setting is the only switch in the widget, and Power BI's own Copilot settings decide who can use it.
- Dragging a report into another group in the settings now slides it into place, along with the rows around it.
- The arrows of a report carousel are now named for screen readers and show while the carousel has keyboard focus, and Tab skips the slides that are out of view.

### Fixed
- Editing, deleting or moving a report in a collection while the settings are filtered by a search no longer removes the collection's other reports.

## 1.87.0 - October 05, 2026

### Changed
- A report that takes long to load in a dialog, on a slide or in a collection tab now shows Power BI's own loading progress after a few seconds, instead of a loading animation until it has finished.

## 1.86.0 - October 02, 2026

### Changed
- Report slides and collection tabs now show their next report faster after the first one.
- While a report loads in a dialog or on a slide, a loading animation shows in its place and the report fades in once it is ready.

### Fixed
- Going through the reports of a carousel or of collection tabs one after another no longer makes Microsoft Teams run out of memory and show "We've run into an issue".

## 1.85.0 - October 01, 2026

### Changed
- Reports, report visuals, and dashboard tiles opened in a dialog now open faster after the first one.
- The Copilot option in a report's settings is switched off and unavailable while the Copilot integration is switched off, with a tooltip explaining that an administrator can switch it on in the Admin center. Users who aren't in the Copilot users list no longer see the option.

### Fixed
- Opening Power BI reports or report visuals one after another in a dialog should make Microsoft Teams less often run out of memory and show "We've run into an issue".
- Embedded reports no longer offer Copilot on a board where the Copilot integration is switched off, or to users who don't have access to it.
- In Safari, reports and collections in the widget's settings can be dragged to reorder them.

## 1.84.0 - September 08, 2026

### Added
- Copilot can now be used in embedded Power BI reports. Switch on the new Copilot toggle, which appears once the action bar is enabled. Copilot is off by default, also for reports that already use the action bar.
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Report counts are shown correctly again in Polish 🇵🇱 and Romanian 🇷🇴.
- The widget now asks for the two Power BI permissions the action bar needs. Once your administrator grants them, personal bookmarks and persistent filters work as intended, and Copilot becomes available.

## 1.83.0 - August 25, 2026

### Added
- Notes can now be added to collections, just like they already could be added to individual reports.
- Bloom Groups can now be selected in the widget's people and group pickers.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.82.0 - August 07, 2026

### Changed
- Improved search mechanic for report lists

## 1.81.0 - July 23, 2026

### Added
- Mixed layout view where you can combine Content & List layouts together using groups
- Hungarian, Romanian and Simplified Chinese language support

### Changed
- Improved icons for 'Move to collection' menu

### Fixed
- Fixed 'Move to collection' menu option being visible when there are no collections

## 1.80.0 - July 21, 2026

### Changes
- Make group header styles consistent with other widgets

## 1.79.0 - July 21, 2026

### Changed
- Changed group headers to better match the original look and feel

## 1.78.0 - July 20, 2026

### Fixes
- Fixed resonsiveness of list layout
- Fixed uppercase group headers & item subtitles
- Fixed missing group headers when only one language is selected
- Fixed inconsistent behavior in content selection & dismissal

## 1.77.0 - July 17, 2026

### Added
- Report collections feature
   - Group PBI content & groups inside collections
- New Tiles layout, to display collections as cards
- Users are now able to remove their own content from the widget without deleting it

### Changed
- Improved UI across the whole widget

## 1.75.0 - April 09, 2026

### Fixed
- Made some performance improvement in communication between widget and web part.

## 1.74.0 - April 01, 2026

### Changed
- Added logic to clear stale local storage values

## 1.73.0 - March 24, 2026

### Changed
- Used new caching framework for better performance, reliability and loading speed

## 1.72.0 - January 29, 2026

### Changed
- The frequency with which access tokens for Power BI embeds are fetched is optimized to lower the chance of undesirable embed refreshes

## 1.71.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.70.0 - September 11, 2025

### Changed
- If fetching the Power BI access token fails, the browser now automatically refreshes while clearing both &#x60;sessionStorage&#x60; and &#x60;localStorage&#x60;.  

## 1.69.0 - August 21, 2025

### Fixed
- Some Dutch translations have been corrected
- Redundant logging has been removed from the widget

## 1.68.0 - July 09, 2025

### Changed
- Added some details to required API permissions needed to run the widget

## 1.67.0 - June 25, 2025

### Fixed
- Removed redundant caching that could cause the browser’s local storage to fill up
- Corrected a broken Italian translation

## 1.66.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

### Fixed
- The widget should no longer fail rendering when running in Teams

## 1.65.0 - June 13, 2025

### Changed
- Removed popout functionality, as PowerBI is not supporting this anymore (for now).

### Fixed
- Implemented a token workaround in SharePoint for PowerBI Dashboards and Scorecards.

## 1.64.0 - June 10, 2025

### Fixed
- Various improvements were made to loading a user&#x27;s access token to improve stability

## 1.63.0 - June 06, 2025

### Fixed
- Implemented a fallback mechanism for retrieving the API token, addressing [this SharePoint issue](https://github.com/SharePoint/sp-dev-docs/issues/10292)

## 1.62.0 - May 20, 2025

### Fixed
- Restored expected functionality of the list view

## 1.61.0 - May 20, 2025

### Added
- Page-level audience targeting for reports

### Changed
- Enhanced tooltip UI for improved clarity
- Refined UI for horizontal page navigation

## 1.59.0 - April 18, 2025

### Fixed
- Fix vertical navigation setting being used in Scorecard &amp; Dashboard sources

## 1.58.0 - March 05, 2025

### Added
- New content source: Scorecard
   - Requires a new permission: Scorecard.Read.All

### Fixed
- Scorecard embeds not working when selected through the &quot;Report&quot; content source

## 1.57.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language
- Person detail cards added to user picker controls used in widget settings

### Changed
- Various under-the-hood performance updates 

### Fixed
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.56.0 - September 10, 2024

### Changed
- Improved German translations.

## 1.55.0 - May 27, 2024

### Fixed
- An issue where scrolling a longer list of Power BI content didn&#x27;t work correctly in the administration settings of the widget
- An issue where adding predefined content in user settings resulted in visually wrongly positioned elements

## 1.54.0 - May 22, 2024

### Added
- Deeplinking functionality for Power BI content
- Info flyout when hovering over content items in list view
- Multi-column display for list layouts

### Changed
- Improved UI for list view and dialogs
- Improved UX for Admin configuration


### Fixed
- Moving items to &#x27;no group assigned&#x27; not working correctly


## 1.53.0 - April 02, 2024

### Added
- Button to save persistent filters / bookmarks manually from a dialog or popout window
- Button to move content between groups without dragging

### Changed
- Improved UX design for User Configuration and Admin Configuration
- Grouping functionality is no longer dependent on layout setting
- Persistent filters are saved automatically when opening a popout window

## 1.52.0 - March 28, 2024

## 1.51.0 - March 26, 2024

### Fixed
- An issue where failing to store data in browser cache caused the widget to render an error

## 1.50.0 - February 08, 2024

### Changed
- Improved translations (FR)

## 1.49.0 - January 25, 2024

### Fixed
- Horizontal and Vertical page navigation options not working in pop-out
- Pop-out window title resetting when opening filter menu

## 1.48.0 - January 24, 2024

### Added
- A new &#x27;Open in new window&#x27; functionality for PBI content dialogs (not available in MS Teams client)

### Fixed
- Source dropdown icons not applying theme color

## 1.47.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.46.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.45.0 - December 11, 2023

### Added
- Support for the Power BI embed action bar

## 1.44.0 - November 30, 2023

### Fixed
- An issue where switching source type to Dashboard caused an exception

### Changed
- Optimization of widget script bundle size

## 1.43.0 - November 15, 2023

### Fixed
- An issue with the user picker, used for audience targeting

### Changed
- Removed 15 minute cache delay

## 1.42.0 - October 05, 2023

### Fixed
- An issue where cached filters were not applied on load

## 1.41.0 - September 28, 2023

###Fixed
- An issue where the horizontal page navigation would not correctly apply the selected page

## 1.40.0 - September 15, 2023

### Fixed
- An issue where Power BI embeds are reloaded when resizing the browser window

## 1.39.0 - August 24, 2023

### Fixed
- An issue where horizontal navigation pivots for list layouts would not update correctly

## 1.38.0 - August 10, 2023

### Fixed
- An issue where the embed disappears when resizing window or going fullscreen
- An issue where slicers are not updated when using the clear button on the embed

### Changed
- Refactored the content dialog to reuse the same embed code as the carousel &amp; preview

## 1.37.0 - July 13, 2023

###Added
- The ability to configure a subtitle for PBI content

## 1.36.0 - June 19, 2023

###Fixed
- An issue where report pages were synched incorrectly between the widget board and content dialog

## 1.35.0 - May 26, 2023

###Fixed
- An issue where cached filters were not applied on first render of PBI content
- An issue where visuals of a hidden page were not selectable from the PBI content Add/Edit dialog
- An issue where the content preview would crash when changing content source
- An issue where the PBI content Add/Edit dialog would crash when selecting a dashboard tile

###Changed
- Removed the Clear functiona

## 1.34.0 - May 16, 2023

### Fixed
- An issue where rendering a single visual in a widget and using a full report as zoom content results in an error when using the zoom function

## 1.33.0 - May 16, 2023

### Fixed
- An issue where users applying changes to slicers on one shared board, see the same changes applied on other shared boards that use the same report.

## 1.32.0 - May 16, 2023

### Fixed
- An issue where working with the new slicers feature could cause an error in the configuration panel

## 1.31.0 - May 15, 2023

### Added
- Support for slicer override and manipulation 

## 1.30.0 - April 18, 2023

### Fixed
- an issue where live filters weren&#x27;t working for multiple columns at once

## 1.29.0 - April 06, 2023

### Added
- Live filters within the same table
- Apply formatting to filter values (specifically DateTime strings)
- Tooltip when hovering over filter values &amp; people picker values

### Changed
- Remove page- and visual level filters from available filters list

### Fixed
- Displayname fix
- Fix number &amp; boolean filters not working
- Fix performance on large collection of filter values (e.g. date filter)
- Fix horizontal page navigation cutting off part of the embed
- Fix available filters when selecting a Visual
- Fix report filters not resetting when enabling custom filters

## 1.28.0 - March 27, 2023

### Changed
- Minor system update to prevent flooding logs with failed access token retrieval


## 1.27.0 - March 24, 2023

### Fixed
- An issue where changes in default filters from an admin perspective weren&#x27;t visible to the user due to caching issues

## 1.26.0 - March 23, 2023

Fix local storage reset when editing admin config.




## 1.25.0 - March 21, 2023

### Fixed
- Various small bugs introduced in last release

## 1.24.0 - March 20, 2023

### Changed
- Some minor feature improvements and fixes for bugs introduced in previous release

## 1.23.0 - March 17, 2023

### Added
- The ability to group PBI-content in the list view
- The ability to apply filters on PBI-content directly in the widget
- Improvements to the add/edit PBI-content dialog

## 1.22.0 - February 17, 2023

### Fixed
- An issue with page visibility in horizontal navigation

## 1.21.0 - February 15, 2023

### Added
- The ability to select individual report _visuals_ to render
- The ability to _clone_ PBI content for quicker creation of content
- PBI content _previews_ as part of the content management
- Content viewed and clicked _events_ to feed the Ichicraft Boards analytics feature

## 1.20.0 - December 08, 2022

### Changed
- Loading page navigation on &#x27;loaded&#x27; instead of &#x27;rendered&#x27;

## 1.19.0 - September 21, 2022

### Fixed
- An issue where all of a sudden the report page picker didn&#x27;t work due to an update in the underlying Power BI REST API

## 1.18.0 - August 25, 2022

### Added
- Option to open a Power BI visual in full screen

## 1.17.0 - July 21, 2022

### Changed
- PBI content in hidden carrousel slides is no longer loaded in the background. Instead, it&#x27;s loaded upon navigating to the slide. This is to prevent unnecessary burdening of the browser.

## 1.16.0 - July 12, 2022

### Fixed
- An issue where long words with no spaces could break the UI of list views of Power BI content

### Changed
- Behavior of zooming in on content is now consistent with the Tableau Reports widget. This means that to open the zoomed in report you now have to click either the title of the widget or the zoom button in the widget header. Clicking on the content (report) itself will no longer 

## 1.15.0 - June 22, 2022

### Changed
- Power BI content not visible in the carousel is now lazily loaded, giving priority to initially visible content

## 1.14.0 - May 24, 2022

### Changed
- Added automatic browser refresh when token retrieval fails
- Improved resizing of widgets and effect this has on responsive reports
- Used PBI bootstrap to speed up loading of PBI content
- Introduced a retry button for when the widget isn&#x27;t able to render somehow

## 1.13.0 - May 13, 2022

### Fixed
- An issue where report page navigation didn&#x27;t offer a scroll bar if the number of pages exceeds page height

### Changed
- Color scheme used by report page navigation

## 1.12.0 - May 10, 2022

### Added
- An option to render alternative page navigation next to a report

## 1.11.0 - May 06, 2022

### Fixed
- An issue where a custom PBI Content title was falsely overwritten in some scenarios

## 1.10.0 - May 05, 2022

### Added
- New layout mode &quot;List&quot;, to display a list of items instead of displaying Power BI content directly.

## 1.9.0 - May 03, 2022

### Added
- Possibility to select a specific page in an embedded report to display by default
- Possibility to hide page navigation in embedded reports

### Fixed
- Handling of title generating based on selected Power BI content

## 1.8.0 - May 02, 2022

### Added
- The possibility to open different Power BI content in the lightbox than what is shown in the widget.

### Changed
- The term &quot;(Power BI) Tile&quot; is replaced with &quot;(Power BI) Content&quot; to better reflect that we support different types of content to be rendered.

## 1.7.0 - March 08, 2022

### Added
- The ability to pick and display a report directly from a workspace

### Changed
- Automatic authentication token refresh in the background (for long browser sessions)
- Sorting of dropdown lists is now alphabetical

## 1.6.0 - November 10, 2021

### Added
- Full support for <span style="color:white;background-color:black">&nbsp;dark&nbsp;</span> themes in MS Teams and SharePoint

## 1.5.0 - October 25, 2021

### Fixed
- An issue where clearing the search box in the configuration panel resulted in an error

## 1.4.0 - October 07, 2021

### Changed
- `84%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.3.0 - June 04, 2021

### Added
- Support for Power BI Apps, you can now view complete reports/apps in a single widget

### Changed
- Improved visualization of loading Power BI data

## 1.2.0 - February 04, 2021

### Changed
- Updates to Portuguese translations after review
- Improvements to exception handling and logging
### Fixed
- Fixed a bug where updating admin configuration as an admin didn&#x27;t result in clearing local cache

## 1.0.0 - March 16, 2020
Initial release 🚀