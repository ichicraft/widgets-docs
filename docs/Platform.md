## 1.163.0 - December 02, 2026

### Added
- A widget without a header bar can now be moved by dragging its top edge.
- The admin settings dialog now has a close button.

### Changed
- Widget state screens, such as deleted, no access and incomplete configuration, now have a clearer layout with a title and a larger icon.

### Fixed
- A widget whose type was removed from the catalog now shows as deleted, with an option to remove it, instead of an empty card.
- Renaming a widget variant no longer reloads every widget of that variant on the page.
- Widgets no longer briefly lose their header tabs while they reload.

## 1.162.0 - November 02, 2026

### Changed
- Users can now edit the header of a section that comes from their board's template, unless the template locks it.
- Users can now choose whether the top section of a board that uses a template shows its header (unless it's locked).
- Locking a section in a board template now also keeps users from editing its header.

### Fixed
- The top section can no longer be saved without a title while its header is set to show on the board.
- The arc of the Hero layout's background now stays above a board's content.
- Tips no longer come up while a widget's dialog is open, where they couldn't be dismissed.

## 1.161.0 - October 29, 2026

### Added
- Boards and board templates can now be split into sections, each with its own layout, title, description and style. Sections are managed from a new Manage sections dialog, reachable from the board menu and the template editor.
- A section can be pinned to keep its place, or locked so users can't move or remove its widgets.
- A section can be collapsed and expanded.
- The theme settings now include section style: divider, header alignment, alternating background and header size, previewed live in the theme dialog.
- A teaching tip introduces the Add section menu item to users who can add sections to a board.
- The board template list can be filtered by All, Personal, Shared and Hidden templates.
- Widgets can ask the board to show their header tabs as a dropdown instead of pills.

### Changed
- A board's widgets now load once they come near the part of the board in view, so long boards open faster.
- A board now fades in when you switch to it.
- Escape now cancels an in-progress widget rename instead of saving it.

### Fixed
- A widget menu no longer closes unexpectedly while the page scrolls.
- Teaching tips no longer appear without scrolling their target into view.
- The connection that watches a configuration list for changes no longer multiplies over time, which caused a growing stream of errors and unnecessary refreshes in long-running sessions.
- The connection that watches a configuration list for changes is now closed when its board is no longer on the page.
- Changes to the admin configuration saved around the same time are no longer cached out of order, which could leave the cached configuration behind the saved one.

## 1.160.0 - October 22, 2026

### Added
- The Bloom Guide, the knowledge base for Bloom Hub, now opens right inside Bloom Intranet, on its home page, from Guide in the header menu.
- Discover more in the widget menu opens the widget's own article in the guide. Admins also find Discover more in the widget details and settings.
- Discover more on Admin center pages opens the article about that page.
- Copy link in the guide gives a link that opens the same article in Bloom Intranet, so you can send an article to a colleague, who reads it in their own language.
- A Bloom Guide section in General settings lets you choose who can use the help articles and interactive guides, who sees What's new, and whether people only get help for the widgets they can add. By default everyone gets help for the widgets they can add, and your current What's new setting is kept. A group you limited Interactive guides to is not carried over: help starts open to everyone.
- The guide follows Bloom Intranet's theme, so it opens in dark mode when Bloom Intranet does.
- Two tips point you to the guide: Guide in the header menu, and Discover more in a widget's menu. They show after you have set up your board, as part of the tour. Admins get one more, once, in the Admin center, about Discover more there, with a View guide button that opens the guide.
- When the guide cannot open, a message says so, with a Try again button where that helps.
- The guide is available to organizations with an active license or trial.

### Changed
- What's new in the header menu now opens the latest product updates in the guide, and its badge shows when there is an update you have not seen yet, for organizations with an active license or trial. The badge checks for updates every hour and when you come back to the tab. Widget and Bloom Group admins now see What's new too.
- In the widget menu, Discover more takes the place of View information for widgets with an article in the guide. Other widgets keep View information.
- A widget's menu stays with its button when you scroll or resize the window, moves back below the button when there is room again, and no longer slides under SharePoint's app bar.
- The tour of tips waits until you have finished getting started.

### Fixed
- On the home board with the Hero header, the hidden search button no longer leaves an empty space in the header.
- The install screen no longer shows the greeting and profile picture, the dark fade at the top of the page, or a white footer. On phones, it no longer shows the navigation and more menus.
- For someone whose language is Brazilian Portuguese or Traditional Chinese, the first load no longer shows European Portuguese or Simplified Chinese before switching to the default language or English.

### Removed
- Interactive guides is no longer a separate item in the header menu or in General settings. The interactive guides are in the guide now.

## 1.158.0 - October 10, 2026

### Added
- A backup remembers the site it was made on. Restoring it on another site, or in another tenant, moves links to the old site to the new one and points site and list settings at their counterparts there.
- After a restore, you see which settings point at a site, list, page or folder that doesn't exist on the new site yet.
- A backup with warnings waits for you to download it, so you get the chance to fix the configuration first.
- A backup lists references that are already broken, and a restore lists the ones it couldn't import.
- A backup warns you when it can't record its site, or can't read a site its settings point to; restored elsewhere, those links stay as they were.
- Backups now include Bloom Groups.

### Changed
- Backups are now always made from the published version, and you get a warning when you or someone else has draft configuration changes.
- Restoring reuses files that already exist on the new site instead of copying them into the Assets library, and puts files from a widget's own folder back in that folder.
- A backup's warnings stay visible while you move around the Admin Center.

### Fixed
- Search scopes, folders and other links that aren't files are no longer turned into files in a backup.
- Backups made on a root site no longer break links to files.
- Restored files keep their names, instead of turning spaces into %20.
- A backup no longer saves an error page as if it were the file, and stores a file referenced by different addresses once.
- Choosing a file that isn't a backup zip now says the file is invalid, instead of reporting that the restore failed.
- Requesting API permissions no longer adds three invalid entries to the trusted script sources in the SharePoint Admin Center. Entries added by earlier versions can be deleted there.

## 1.157.0 - October 02, 2026

### Changed
- Dragging an entry in an admin center list now lifts a copy that follows the pointer, while a shaded slot shows where it will land and the other entries slide out of the way.
- Large admin center forms, such as the theme editor, open faster.

### Fixed
- Custom widgets built on React 16, such as those created from the widget template before September 2026, respond again in their admin settings, their user settings and the buddy flyout. Since 1.156.0, clicks, typing and drag and drop did nothing there, while hovering still showed.
- Lists in a custom widget's settings or flyout can be reordered by dragging again: a dragged item no longer stays stuck to the pointer when it is let go outside the widget, and in Safari it can be picked up.
- In Safari, boards can be reordered by dragging again in the navigation panel, the More menu and the navigation group menus.
- In Safari, entries in admin center lists can be picked up and dragged again.
- When an entry in an admin center list is dragged quickly, the landing slot follows the pointer straight away, and a fast drag past either end of the list lands at that end.
- An entry dragged to the top of an admin center list keeps the usual spacing to the entry below it, and a reordered list no longer shows its old order for a moment when the entry is dropped.
- Choosing Rename in a widget's More options menu or header menu keeps its title field open for editing, instead of closing it straight away.

## 1.156.0 - September 28, 2026

### Added
- Administrators can switch on the Copilot integration in the admin center's general settings and choose who may use it. An empty list allows everyone.
- Widgets can be shown without a card/background, with their header actions on top of them when hovered.
- Right-clicking a widget's header opens its header menu.
- Widgets can show an icon and a badge in their header, and limit it to the actions a user can take right away.
- Widgets can follow their size, the selected tab, dragging and resizing, their settings permission, and theme and design changes without being reloaded, and can line their content up with the board's columns.
- Buddies that don't fit move into an overflow menu, from which they can be dragged back into the bar, and every buddy shows its name in a tooltip.
- The admin center has a compact navigation on narrow screens, and on mobile it opens from the header's more menu.
- The draft preview bar shows which draft configurations are being previewed.

### Changed
- Widening a widget into a neighbour pushes the neighbour aside instead of moving the widget you are resizing.
- A widget's title, icon, badge, tabs and header style from the previous visit show right away while it loads.
- The buddy bar docks to the bottom on tablets as well as phones.
- The header search box switches between a button and a full box to fit the space available.
- The greeting always shows the time-of-day message, in a smaller size on narrow screens.
- The mobile header runs edge to edge and shows the profile picture and the debug button, and the board navigation panel opens with an animation and shows the logo.
- In the Hero layout the greeting sits evenly below the arc background, and the buddy bar uses the special element background.
- While settings are saved, the header shows a spinner with a tooltip instead of a label.

### Fixed
- Dragging and resizing widgets is more reliable: swaps happen at the same point for every widget, resize handles keep up with fast movements, and a widget no longer grows while it moves up during a resize.
- A widget's header no longer stays hidden after the widget stops hiding it.
- New users see their configuration package's theme on the welcome screen instead of the default one.
- The introduction tips no longer flash the wrong tip on load, or stay away behind a tip that can't be shown yet.
- SVG and Copilot icons are no longer off-centre, too small or blank in widget command bars, menus and lists.
- Bloom Intranet no longer flashes the greeting or a different theme while it loads.
- No scrollbar appears beside the left navigation when there is nothing to scroll, and the docked buddy bar on mobile no longer covers the last widget.
- Editing rich text in the admin center no longer fails next to a widget with its own rich text editor, such as Sticky Notes.

## 1.155.0 - September 15, 2026

### Fixed
- The debug icon in the header no longer appears for everyone.

## 1.154.0 - September 11, 2026

### Added
- A "Greet users by first name" toggle under Design, Header style. Switch it off and the header greets everyone with just the time of day, with correct punctuation in every language.

## 1.153.0 - September 10, 2026

### Added
- Widget developers can debug several widgets at once. The debug menu lists what is being debugged, where each bundle is served from and when it loaded, and lets you start or stop a widget and add it to the board. Debug mode is offered only when the web part is served from your own machine.
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.
- A Show sidebar control in the widget and board libraries.

### Changed
- The filter sidebars in the widget and board libraries have been reworked, along with the widget and board cards.
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the platform current.

### Fixed
- The buddy bar's context menu is positioned correctly again, and its admin settings action is available again.
- The Create button in the shared boards panel has the right padding.
- A card's corner action and footer now sit the same distance from every edge.
- Links now open in an isolated tab, and only ordinary web addresses are opened.
- Debugging a widget no longer adds a duplicate of it to the widget library, next to the variants that are already there.
- The search box in the Bloom Groups admin settings is labelled in Hungarian 🇭🇺, Romanian 🇷🇴 and Chinese 🇨🇳 instead of falling back to English.

## 1.152.0 - August 26, 2026

### Fixed
- A page with both Bloom Hub and Bloom Elements no longer shows an error screen or stops responding in one of the two web parts. This was most likely to happen when using Bloom in a language other than English.

## 1.151.0 - August 25, 2026

### Added
- Bloom Groups: a new, flexible way to combine SharePoint groups and individual users, making user pickers easier to configure. Use them across Bloom Intranet and its widgets without needing to create a separate group in SharePoint.
- Bloom Groups are configured in Bloom's Admin Center.
- Bloom Groups can be given owners, who can add new members and edit the group's metadata, similar to Shared Board owners.

## 1.150.0 - August 17, 2026

### Fixed
- Board template enforcement is now only applied on existing boards
- A console error message stating some invalid action on redux state should no longer appear

## 1.149.0 - July 29, 2026

### Fixes
- Fix buddy badge props not applying correctly

## 1.147.0 - July 29, 2026



## 1.145.0 - July 27, 2026

### Added
- Simplified Chinese, Romanian & Hungarian UI language support

## 1.143.0 - July 24, 2026

### Fixes
- Fix crash when toggling off widget push data

## 1.141.0 - July 22, 2026



## 1.139.0 - July 18, 2026

### Fixed
- Navigation items could show unreadable text colors when using a custom active background color
- Navigation item context menu button and badges could be invisible when the active and active text colors match
- The Layout selector didn't open in the template editor and shared board editing bar

## 1.138.0 - July 17, 2026

### Added
- New Hero layout option for themes
    - Hero-style central search box
    - Hero-style buddy bar
- Descriptions for personal boards (rendered as a tooltip)
- Personal board description support for configuration packagaes
- Configurable spacing between widgets on a board
- Configurable theming for urgent messages
- More color options for buddy, header & navigation elements
- Improved theme backgrounds
    - Split background type and overlay type, allowing for a Color + Gradient background combination
    - New 'Arc'-style background overlay (upwards or downwards curve)
    - Configurable vertical overlay position for gradient overlays
    - Configurable zoom, position & blur for image backgrounds

### Changed
- Improved UI for dialogs throughout the application
- Improved UI for Configuration Packages & Design panels in admin center
- Improved UI for urgent messages
- Improved UI for horizontal & vertical board navigation
- Improved buddy bar rendering on mobile

## 1.137.0 - July 16, 2026

### Fixed
- The + button in widget library now correctly honors active licenses and doesn't disable when no Bloom Elements license is active

## 1.136.0 - July 14, 2026

### Fixed

- When using the Save & Sync feature of board templates, widgets that were removed from the template will now also be removed from user's boards if the user didn't do any configuration/customization to the widget. Previously, those widgets would remain on a user's board.
- Changes to configuration packages are now correctly enforced to existing/enrolled users.

## 1.135.0 - July 01, 2026

### Changed
- Non-functional system updates

## 1.134.0 - June 30, 2026

## 1.133.0 - June 30, 2026

### Changed
- Improved loading widgets under poor network conditions

## 1.131.0 - June 29, 2026

### Changed
- Minor technical improvements

## 1.130.0 - June 28, 2026

### Fixes
- Fix Bloom Elements trial message bar shown, even though client has Bloom Hub license.
- Fix broken @ic/controls imports causing several admin center screens to crash.
- Fix search box in widget library not maintaining search terms after switch to widget details
- Fix performance issue rendering widget library
- Fix search box in widget library behaving sluggish on typing
- Fix shared board losing published by info when publishing quickly after saving draft

## 1.128.0 - June 23, 2026

### Fixed
- The people picker field no longer gets stuck in a loop, causing the application to break.

## 1.125.0 - June 21, 2026

## Added
- New product: Bloom Elements. Place widgets in a webpart, on any SharePoint page.
  - Start a free 30-day trial license from the admin center Licenses panel
  - New &#x27;Allow as web part&#x27; toggle for widgets (selectable via the Bloom Elements web part)
  - For more information, visit: https://bloomintranet.com/elements/
- Stock Images tab in file picker

## Changed
- Complete product rebranding from Ichicraft Boards to Bloom Intranet
- Widget&#x27;s admin config is now configured through the settings icon in the widget header (instead of the context menu)
- Improved widget&#x27;s &quot;View information&quot; dialog
- Improved UX across the admin center
- Improved UX in admin widget library
  - Widgets now have a quick-access context menu


## 1.124.0 - June 11, 2026

### Fixed
- Product should no longer fail immediately when trying to fetch user&#x27;s security groups.

## 1.123.0 - June 11, 2026

## Added

- **Default template for package boards.** Admins can now pick a default template per package board in the Edit board dialog (shown only when multiple templates are selectable). When a user new to the package has access to the default template, it is applied silently without showing the template picker. If the template isn&#x27;t available to the user the picker still appears as usual.

## Fixed

- Fixed an issue where users without an &#x60;accountCreated&#x60; date were shown an error message instead of their boards.
- Fixed an issue where some users received a duplicate personal board because the package board wasn&#x27;t linked to their existing personal board.

## 1.122.0 - June 02, 2026

### Changed
- Minor update that should help clearing cached tokens in scenarios where API calls are failing due to invalid tokens

## 1.121.0 - April 13, 2026

### Changed
- Whenever possible, a user&#x27;s board will now always be connected to a template, giving more control to administrators (only applies to modern templates that don&#x27;t use legacy pushed widgets)

### Fixed
- Whenever a board template is deleted that was explicitly selected in a configuration package, the configuration package will show a warning
- Templates don&#x27;t show legacy push warning in template list when there are no more widgets that are actually being pushed
- Restoring a back-up now properly displays progress when assets are being uploaded and widgets are being restored
- Legacy pushed widgets now work correctly again when no templates exist
- Templates with only one widget no longer break upon being applied to a user&#x27;s board

## 1.120.0 - April 08, 2026

### Fixed
- Application is no longer hidden in certain tenants when a SharePoint footer is rendered.

## 1.118.0 - March 25, 2026

### Fixed
- Widgets from a Shared Board template no longer reappear automatically when being removed from a Shared Board

### Changed
- New caching framework is now being used by the entire solution
- Upon widget deletion, cached data is no longer left behind

## 1.116.0 - March 07, 2026

### Fixed
- Installation of Ichicraft Boards now succeeds in rare cases where the “Everyone Except External Users” group is not present with the default identifier &#x60;c:0-.f|rolemanager|spo-grid-all-users/${tenantId}&#x60;.

### Changed
- Reduced the loading footprint for urgent messages and shared boards.

### Removed
- Removed the CSP trusted sources check, as Microsoft now actively enforces CSP rules.

## 1.115.0 - February 02, 2026

### Fixed
- Parsing license start date should no longer fail and cause the app to break

## 1.113.0 - January 19, 2026

### Fixed
- The solution should no longer try to save the user configuration on each page load when configuration packages are used in relation to buddy bar items

## 1.112.0 - January 16, 2026

### Added
- Ichicraft Boards now shows a warning message when its script sources are not configured as &quot;Trusted script sources&quot;

### Fixed
- Registering a new installation no longer adds multiple registration records in the back-end
- The correct API permission is now required for when the urgent messages push notification feature is activated

## 1.111.0 - December 21, 2025

### Changed
- Installation process is updated to facilitate multiple registrations per tenant
- Various security related updates were made to the back-end service, including the introduction of industry standard security headers to HTTP responses

## 1.108.0 - November 28, 2025

### Fixed
- During back-ups, all images should now be included for widgets that include their own content, like Marketplace and Inform &amp; Onboard
- Installing Ichicraft Boards now automatically uses the latest available setup packages

## 1.107.0 - November 26, 2025

### Changed

- Improved French and Italian translations of the onboarding interface.

## 1.106.0 - November 25, 2025

### Fixed

- Rendering a shared board no longer cause an error when they contain widgets that aren't visible to everyone. 

## 1.105.0 - November 25, 2025

### Added

**Improved board templates system**

- User restrictions (**move**, **delete**) can now be configured directly on a board template — no need to use the old &quot;Pushed widgets&quot; feature.
- Board templates are no longer just a one-time blueprint:
  - Changes to user restrictions are automatically applied to all boards using the template.
  - Newly added widgets in the template are automatically added to users’ boards.
- Templates can now be **synchronized** to apply the latest layout to all linked boards.
  - User settings are preserved during synchronization.
- Added descriptions for board templates.
- Templates can now be available for **both personal and shared boards** (instead of only one).
- Templates using the old &quot;Pushed widgets&quot; system can be **migrated** by switching to the new system in Template Details.
- Added **search bar** and **display options** in the Board Templates panel (Admin Center).
- Improved UX for the templates list, details, and editor.
- Admins can now see which template is linked to a shared board in the Board Library.

### Changed

**Onboarding tour**

- The tour can now be skipped using a &quot;Skip tour&quot; button.
- Teaching tips are now dismissed automatically when performing the described action (no need to click Next).

**Consistency of terms &quot;Lock&quot; and &quot;Pin&quot;**

- *Lock* is used when a user **cannot delete** an item.
- *Pin* is used when a user **cannot move** an item (e.g., widgets).
 
**Boards UX**

- Widgets now visibly “pick up” when being moved.
- Widgets can now be resized from the left side as well.
- Widget sizes are now preserved when resetting a board.
- User-added widgets without configurations are now also carried over when resetting a board.

### Fixed

- Fetching granted API permissions should no longer fail when SharePoint app registration has granted permissions for more than 15 different API endpoints.
- Analytics plugin maintenance no longer shows deprecated Google Analytics sample configuration


## 1.104.0 - November 04, 2025

### Fixed
- Images and other assets should now be correctly included in Ichicraft Boards backups

## 1.103.0 - October 08, 2025

### Fixed
- Prevent a scenario where widgets in the Buddy Bar could cause fatal errors

## 1.102.0 - October 04, 2025

### Fixed
- Reduced the number of logged false-positive exceptions caused by network related issues or users switching boards

## 1.101.0 - October 03, 2025

### Fixed
- Creating and restoring a backup now correctly resolves board owners if restored within the same tenant
- User configuration should no longer refresh without reason

### Changed
- Core solution is now responsible for logging components used by widgets

### Added
- Solution is now capable of catching more unexpected situations than before, providing a more user friendly experience when this happens

## 1.100.0 - September 30, 2025

## Fixed
- Fixed incorrect French &amp; Italian translations during onboarding
- Fixed main context menu in French &amp; Italian being too wide due to long translations

## 1.98.0 - September 12, 2025

### Added
- Widget developers can now update user configs directly via &#x60;WidgetContext&#x60;, without using the User Config panel  
- Widget developers can now access a widget’s parent ID through &#x60;WidgetContext&#x60;

### Changed
- Improved UI for person cards, API permissions, changelog, buddy error states, and widget debugging
- Improved loading performance of buddies from configuration packages 
- Improved loading performance of the central search box

## 1.97.0 - August 28, 2025

### Changed
- Our monitoring services now support tracking over ichicraft.com domain

## 1.95.0 - August 20, 2025

### Fixed
- Fixed file upload not working when no file extensions are specified

## 1.93.0 - August 07, 2025

### Added
- Widget developers can now add a release type (&#x27;alpha&#x27;, &#x27;beta&#x27; or &#x27;release&#x27;) to the widget manifest, which will be shown in the widget library in Admin Center.
- Widget developers can now override the default onClick behavior of a Buddy in the buddy bar (to e.g. open a dialog instead of the widget).
- Widget developers can now display an image in a widget header tab, instead of an icon.

### Changed
- Improved UI for widget thumbnails &amp; Widget Library
- Improved UI for Analytics panel
- When pushing a Shared Board, the setting &quot;Allow visitors to delete this pushed board&quot; is now enabled by default

### Fixed
- Fixed widget thumbnail images being rendered inconsistently across the application

## 1.91.0 - July 18, 2025

### Added  
- `.agent` files now display the correct icon in file pickers  

### Fixed  
- Improved file type validation when uploading files through the file picker  
- File pickers now display a fallback icon for uncommon or unknown file types  
- Opening the Admin Center via the context menu in a widget header no longer causes the application to break  

## 1.90.0 - July 15, 2025

### Added  
- Configuration package improvements: 
    - Support for multiple personal boards  
    - Control over available board templates for managed and additional boards  
    - Ability to specify which personal board widgets should be pushed to  
    - A default configuration package for *Everyone* is now always present (lowest priority, cannot be deleted but can be configured)  
- Option to disable pushed widgets in a board template 

### Changed  
- Analytics events for *Primary board* and *Additional board* are now unified under a new *Personal Board* category  
- UI improvements across the Admin Center, including:  
    - Configuration packages  
    - Board templates  
    - Urgent message lists  
- Enhanced UI for the board template editor  
- Improved navigation UI in the Admin Center  

### Fixed  
- Deleting a shared board from the Admin Center only worked if the board was pinned to the user’s navigation  
- Central board resets were always applied *Silently*, regardless of the configured setting  
- Additional Buddy Bar widgets were pushed even when a buddy of the same type was already present  
- Teaching Tip for a pushed widget could appear partially outside the visible window  
- &#x27;Add navigation group&#x27; action was missing when the user wasn’t allowed to create boards  
- Added some missing translation keys  
- Editing urgent messages during daylight saving time (DST) no longer adds an extra hour to the publication date  

## 1.89.0 - July 09, 2025

### Changed
- Rebuilt the mechanism for ensuring correct API permissions are granted
- Simplified the installation of Ichicraft Boards by removing the separate ‘API Permissions’ step, now handled as part of the automatic installation process
- Widgets missing required API permissions now display clearer, more descriptive error messages
- API permissions for widgets can now be marked as optional and include a justification to explain why the permission is needed
- When shared boards or urgent messages are deleted through the Ichicraft Boards UI, they are now moved to the recycle bin and can be restored

### Fixed
- The app no longer continues fetching urgent messages after the user navigates to a different SharePoint page or site
- It is no longer possible to duplicate a personal board when the setting to allow multiple personal boards is disabled

## 1.88.0 - June 26, 2025

### Fixed
- Organizational assets libraries should now show up correctly for all users across all file pickers

## 1.87.0 - June 19, 2025

## Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.


## 1.86.0 - June 12, 2025

### Fixed
- Creating or resetting a board when no templates are available no longer prevents users from adding widgets

## 1.85.0 - June 05, 2025

### Fixed

- Board reset now works even when no templates are available to the user
- Fixed a crash when resetting a board that contains a broken or unavailable widget with configuration
- Re-enabled the ability to delete broken widgets from the Buddy Bar

### Added

- Added `icb-Board-Scroll` class to the root scrollable element of the application

## 1.84.0 - June 03, 2025

### Fixed
- Widget audience rules were not being enforced for widgets already added to the board
- Shared board layout editor was not functional when accessed by an administrator
- Some elements were hard to reach on touch-only devices like tablets

## 1.83.0 - April 25, 2025

### Fixed
- Fixed an issue where checking if a user can create shared boards sometimes results in an exception for the user

## 1.82.0 - April 25, 2025

### Added
- Duplicate functionality for widgets and boards
  - Create a shared board based on a personal board
  - Create a personal board based on a shared board
  - Copy a widget directly to another board or to the buddy bar
- Improved board library in Admin Center
  - View who is currently working on a draft
  - View owners, visitors and push information
  - Manage access, duplicate, delete shared boards
- View draft &amp; owner information when pinning shared boards
- You can now move widgets to a shared board
- You can now set your start board (enabled through configuration packages)

### Changed
- Improved widget error state UI
- Improved widget rename UI
- Improved widget &amp; board context menus
- Moved &#x27;Edit navigation&#x27; action to a separate context menu in the horizontal navigation

### Fixed
- Fixed widgets still being rendered even when they&#x27;re not allowed in that scope (personal, shared, buddy)

## 1.80.0 - April 03, 2025

### Changed
- It&#x27;s now possible to force the web part to render in full height, even when other web parts are on the page.

### Fixed
- The app should no longer crash when performing a board reset when a user had one or more widgets on its board that weren&#x27;t available anymore.

## 1.78.0 - March 20, 2025

### Fixed
- Urgent messages now work correctly when a user&#x27;s language preference is set to Italian 🇮🇹.  
- The vertical navigation menu, opened via the hamburger menu button, can now be styled properly.  
- **.webp** files now display the correct file type icon in the file picker. 

## 1.77.0 - March 19, 2025

### Added
- Administrators can now force a reset of users&#x27; personal boards, ensuring that updates—such as a revised board template—are applied. This option is available in the **Advanced** section of the **Admin Center**.

## 1.76.0 - March 12, 2025

### Added
- Option to maintain previously made widget settings when resetting your board

### Changed
- Improved UI for special element surfaces, such as an Empty Board
- Improved Polish translations

### Fixed
- Missing translations in Layout Editor

## 1.75.0 - March 05, 2025

### Added
- It is now possible to select users and/or groups that need to see the Ichicraft Boards What&#x27;s New section, as opposed to the all or nothing toggle it used to be

### Fixed
- An issue where using rich text editors in the admin center caused errors when used in combination with the Sticky Notes widget

## 1.74.0 - February 22, 2025

### Fixed
- An issue where the hamburger left navigation didn&#x27;t work well with large numbers of menu items
- An issue where menu item titles were cut off without giving access to the original long title
- An issue where 6-column layout wasn&#x27;t available anymore on larger screens in combination with left navigation
- An issue where discarding someone else&#x27;s widget changes wasn&#x27;t possible due to a UI issue

## 1.73.0 - February 19, 2025

### Added
- Additional design options, such as colors for the header, navigation and badges
- Globally defined colors, for easier configuration of color fields
- Configuration of multiple themes / brandings
- Theme setting for configuration packages
- Configuration of multiple backgrounds users can choose from
- Polish translation support

### Changed
- Increased widget row height
- Improved UI for board navigation, badges and Color Picker fields
- Replaced custom User Card behavior with the default SharePoint behavior
- Optimized bundle size for faster initialization


## 1.72.0 - February 06, 2025



### Fixed
- An issue where the installation of Ichicraft Boards couldn&#x27;t proceed due to a failure in detecting granted API permissions

## 1.71.0 - January 21, 2025

### Fixed
- A bug where the Buddy Bar didn&#x27;t disappear completely when the placeholder was dismissed
- A bug where selecting a tab from within a widget&#x27;s code didn&#x27;t work correctly
- A bug where the correct boardType wasn&#x27;t provided to a widget when a widget resides in the Buddy Bar
- Some issues in the analytics feature, not providing the correct event details in all cases

## 1.69.0 - December 21, 2024

### Fixed
- An issue where a removed Shared Board could cause the app to fail when users try to navigate to that missing board
- An issue where the Buddy Bar teaching tip wasn&#x27;t presented to users that immediately get buddies from a configuration package

### Changed
- Some small visual improvements to the rendering of the Buddy Bar

## 1.68.0 - December 19, 2024

### Fixed
- An issue where widget titles that were supposed to be clickable (like with Inbox and Upcoming Meetings), no longer were

## 1.67.0 - December 16, 2024

### Fixed
- A bug where the new Buddy Bar rendered twice on mobile devices in some scenarios

## 1.66.0 - December 13, 2024

### Added
- The Buddy Bar (quickly check out our [blog](https://ichicraft.com/buddy-bar-ichicraft-boards/) for the details!)
- The ability to move widgets between personal boards and the Buddy Bar
- Various new CSS classes that can be used to override styling Ichicraft Boards
- Some minor improvements to the administration of configuration packages

### Fixed
- An issue where sometimes the buttons in the header (top right) remained active when hovering over them quickly
- Inconsistencies with some translations

## 1.65.0 - October 25, 2024

### Added
- New feature that allows Urgent Message editors to send push notifications to the audience of a message. These notifications appear as activities in the end user&#x27;s Teams activity feed. Check out [our blog](https://ichicraft.com/push-notifications-urgent-messages-ichicraft-boards/) for more information!

### Changed
- Made various improvements to the API permission panel in the admin center

### Fixed
- An issue where an error was rendered when opening an empty folder or library in the file picker component
- An issue where the organizational library couldn&#x27;t be used for centrally managed assets from within the file picker component
- An issue where audience targeting didn&#x27;t always work correctly with external users (widget updates will follow)

## 1.64.73 - October 14, 2024

### Added
- An About page to the Admin Center with contact information
- A changelog section to the About page that shows information about new releases of Ichicraft Boards

## 1.64.72 - October 02, 2024

### Fixed
- An issue where users see duplicate personal boards in their navigation

## 1.64.71 - October 02, 2024

### Fixed
- An issue where using the Configuration Packages tab fails in the Admin Center for some older installations
- An issue where additional personal boards are falsely automatically created

## 1.64.70 - October 01, 2024

### Fixed
- A bug that can cause older installations to fail when navigating to the Configuration Packages feature in the Admin Center

## 1.64.69 - September 30, 2024

### Fixed
- Multiple issues in using configuration packages without using the Shared Boards features
- An issue where, as an administrator, you couldn&#x27;t always update a shared board
- An issue where in some cases, warning symbols weren&#x27;t immediately visible when entering the admin center

### Changed
- It&#x27;s now possible to create configuration packages without preselected boards and only include a central search box configuration
- Creating a new shared board from the admin center now automatically has admin view

## 1.64.68 - September 17, 2024

### Changed
- Added some extra logging
- Removed a duplicate call to an internal function

## 1.64.67 - September 13, 2024

### Changed
- Made some improvements to dark mode rendering

## 1.64.66 - September 07, 2024

### Added
- A central search box can now be provided to open our new search center (using our the new Search Widget)
- Ability to use tab navigation in a widget header

### Changed
- The concept of Navigation Policies has evolved into Configuration Packages, where it&#x27;s now possible to select boards, but also configure a central search box
- Updates to the rendering of the core command bar buttons in the top right

### Fixed
- German translations used by the core product

## 1.64.65 - August 14, 2024

### Fixed
- An issue where navigating back and forth between a page with the Ichicraft Boards web part and another SharePoint page sometimes results in an error in Ichicraft Boards.

## 1.64.64 - July 25, 2024

### Added
- Support for our new API and CDN URL&#x27;s that run under our own ichicraft.com domain

### Fixed
- An issue where during a clean installation, multiple attempts are done to store draft configuration items even though the storage list isn&#x27;t provisioned yet

### Changed
- Automatically fetching urgent messages now stops after 5 failed attempts
- Made some improvements to recover from a connection loss to central PnP JS object
- Added more user role information to widget context, to be used by widget logic

## 1.64.63 - July 12, 2024

### Fixed
- An issue with the new widget administrators functionality that caused an error for end users

## 1.64.62 - July 11, 2024

### Added
- &#x27;Widget administrators&#x27; field for a widget variant, to allow other users/groups to edit its admin configuration
- &#x27;Open in admin center&#x27; button to the widget command bar ,for administrators
- Rich text support for widget instructions
- Open/close button for filter panel in the admin widget library

### Changed
- Rebranded admin settings menu to &#x27;Admin center&#x27;
- Widget variant titles and subtitles now have a maximum length of 40 and 60, respectively
- Improved UI for the admin widget library
- Improved UI for the vertical board navigation panel
- Improved board template editor for administrators

### Fixed
- An issue where the &#x27;Show&#x27; button in the vertical board navigation panel would be positioned incorrectly
- An issue when trying to parse an incorrect etag value
- An issue where an installation file would always be fetched, even though the application was already installed
- An issue where the SuiteNavPlaceholder element of SharePoint sites was still visible when embedding them in a dialog

## 1.64.61 - June 26, 2024

### Added
- New properties provided to the WidgetContext (sp, spHttpClient, spHttpClientConfiguration), used to communicate with the SharePoint REST api

### Changed
- Improved ColorPicker UI
- Improved bundle size

## 1.64.60 - June 12, 2024

### Added
- Layout editor for Shared Boards
- Missing tooltips for disabled board/widget actions
- Ability to render widget command bar buttons in the more/overflow menu
- Additional properties for widget command bar buttons
  - Disabled
  - Highlighted
  - Cursor

### Changed
- Widget command bar will now automatically move overflowed items to the More menu
- Improved styling for Shared Boards preview and publish bars
- Improved styling for tooltips across entire software
- Improved styling for Add and More buttons in the main command bar

## 1.64.59 - May 28, 2024

### Fixed
- An issue where trying to restore an Ichicraft Boards backup that doesn&#x27;t contain urgent messages or shared boards, resulted in an error
- Some translations
- Various issues in Ichicraft Boards Lite
- Dismissed pushed widgets not resetting when resetting your Home board
- Widget titles sometimes not being tracked in analytics
- Security validation errors when SharePoint token expires after 30 minutes
- An issue where a unique Teams package ID wasn&#x27;t always generated after installing Ichicraft Boards

## 1.64.58 - May 22, 2024

### Added
- Support for deep linking, to be used by widgets
- Additional debug information for widget developers when debugging a widget locally

### Changed
- Tweaked UI of urgent messages

### Fixed
- Full height not working anymore in Teams personal app
- An issue where the urgent messages link in the navigation didn&#x27;t show consistently
- An issue where shared boards weren&#x27;t always pushed correctly

## 1.64.57 - May 08, 2024

### Added
- Quick edit button for urgent messages (if the user has the correct permissions)

### Fixed
- A redirect issue when clicking on a link in the urgent message short description
- Image picker components not having the correct height

## 1.64.56 - May 08, 2024

### Added
- Short description field for urgent messages

### Changed
- Improved urgent message UI
- Increased width threshold where vertical navigation is hidden

### Fixed
- An issue where urgent messages did not appear when timezone UTC+00:00 was selected
- An issue where embedded Excel files were not rendered correctly
- An issue when importing a backup with the shared boards feature disabled

## 1.64.53 - May 01, 2024

### Fixed
- An issue where the installation would fail when the &#x27;Everyone except external users&#x27; group is missing

## 1.64.52 - April 26, 2024

### Added
- Improvements of the iframe dialog used by certain widgets to open URLs
  - Added &#x27;back&#x27; and &#x27;forward&#x27; buttons for SharePoint sites
  - Added &#x27;open in new window&#x27; button
  - Added ability to override dialog header icon and title

### Fixed
- Some visual issues in the widget header link buttons (e.g. show all)
- An issue where a missing publication date caused the urgent messages becoming unmanageable

### Removed
- Redundant functionality to import and export board configuration files

## 1.64.49 - April 24, 2024

### Changed
- Minor update in generated SharePoint package file

## 1.64.48 - April 17, 2024

### Fixed
- Removed logs to the developer console

## 1.64.47 - April 11, 2024

### Fixed
- An issue where navigating from a page with Ichicraft Boards to another (web part) page caused the scrollbar to disappear
- An issue where navigating from one installation of Ichicraft Boards to another installation in the same tenant sometimes caused the wrong information to appear

## 1.64.46 - April 04, 2024

### Fixed
- An issue where the product didn&#x27;t always render correctly in full-height

## 1.64.44 - March 27, 2024

### Added
- Widgets can now render a textual link in the widget header (command bar)

### Fixed
- An issue where the publication date of urgent messages wasn&#x27;t correctly exported in the back-up process

## 1.64.43 - March 20, 2024

### Fixed
- An issue where changes to large configurations couldn&#x27;t be stored as draft
- An issue where urgent messages couldn&#x27;t be published at a predefined time

## 1.64.42 - March 18, 2024

### Added
- Multiple administrators can now update Ichicraft Boards configuration simultaneously
- Draft configuration changes are now maintained/remembered between browser sessions/reloads
- Administrators can now select which sections of their draft configuration they want to save/discard
- Missing documentation was added for a CSS override class used by the App Launcher Widget

### Changed
- Improved Widget Library UX in admin panel
- Improved responsiveness of admin panel

### Fixed
- An issue where pushed widgets weren&#x27;t pushed correctly to users who created their personal board in an older version of Ichicraft Boards
- An issue where a required API permission scope like &#x27;User.ReadWrite&#x27; was listed as &#x27;not granted&#x27;, even though the permission scope &#x27;User.ReadWrite.All&#x27; (which is an extension of User.ReadWrite) was granted
- An issue where a widget that was resizable, movable and pushed to the top-right corner of a board, could not be resized in the horizontal direction

## 1.64.41 - February 20, 2024

### Fixed
- A bug where uploading a custom widget in some scenarios results in a fatal error
- Some incorrect translations

### Changed
- Made improvements to storing user configuration

## 1.64.40 - February 08, 2024

### Added
- The ability to change the default language of an installation of Ichicraft Boards

### Changed
- Improved many translations across different languages

### Fixed
- An issue where declared analytics preferences in custom widget manifests were discarded upon  uploading the manifest file
- An issue where the wrong language was used in the application and some widgets failed rendering in scenarios where the user uses a language not available as an Ichicraft Boards system language (like Polish)
- An issue where the wrong keys where used when storing settings in local storage cache

## 1.64.39 - February 01, 2024

### Fixed
- An issue where the current board resets when switching tabs in the file picker

## 1.64.38 - January 24, 2024

### Fixed
- A bug where urgent messages couldn&#x27;t be managed if Shared Boards feature wasn&#x27;t activated

## 1.64.37 - January 24, 2024

### Added
- An alternative way to move boards to a different group using a new Move option in their contextual menu

### Changed
- Urgent messages can now be targeted to multiple shared boards
- Urgent messages now display the publication date

## 1.64.35 - January 16, 2024

### Added
- Option to add navigation groups to organize your boards

### Changed
- Element border radius is now applied to most context menus in the core product
- Hamburger menu is now also used on mobile when using the horizontal navigation layout setting
- &#x27;Change title&#x27; option for boards is now called &#x27;Rename&#x27;, to be consistent with renaming widgets
- Titles for personal boards are now edited within a dialog instead of in-line
- Improved design for various dialogs (Add/edit personal board, delete board, reset board)
- Improved UI for horizontal navigation layout

### Removed
- Option to move boards left and right when using the horizontal navigation layout setting (this can now be done through the &#x27;Edit navigation&#x27; option

### Fixed
- Board templates overflowing when there are 6 or more to choose from.
- Vertical navigation menu closing when dismissing nested dialogs
- Board navigation hover animation triggering on initial load

## 1.64.34 - January 11, 2024

### Fixed
- A bug where no board was displayed when using a non-existing board ID in the url
- A bug where the main personal board of a user gets a new ID upon each visit

## 1.64.33 - January 09, 2024

### Fixed
- An issue where it was possible to select a blank board on the primary personal board on first run

## 1.64.32 - December 22, 2023

### Fixed
- An issue where duplicate log messages were sent
- An issue where, after resetting ones profile, a board wouldn&#x27;t appear until a browser refresh was done

## 1.64.30 - December 19, 2023

### Fixed
- An issue where diagnostic logging sent duplicate messages

## 1.64.29 - December 19, 2023

### Added
- The ability to share links to shared boards with colleagues

### Changed
- The Teams package generator to include more options and allow versioning

### Fixed
- Various issues to smoothen the installation process

## 1.64.28 - December 11, 2023

### Added
- A whole new installation experience, where default configurations can be picked to allow for a more complete first experience of Ichicraft Boards
- A new CSS class `icb-Board-RootInner` for overrides on one of the core elements of Boards

### Changed
- Removed the manual &quot;Full height&quot; setting and replaced this with smart detection of optimal rendering

### Fixed
- Several issues with the new Backup and Restore advanced features

## 1.64.26 - November 22, 2023

### Added
- New functionality to fully backup (or restore) an installation of Ichicraft Boards

### Fixed
- An issue where the wrong fields were rendered in the Teams admin section
- An issue where the navigation showed a footer section under the wrong circumstances
- An issue where an error occurred if the manifest of a widget could not be loaded
- An issue where an error occurred if no translations were available in the manifest of a widget

### Changed
- Widgets can now have an icon as default thumbnail

## 1.64.25 - November 09, 2023

### Fixed
- An issue where in some cases the icon for resetting something wasn&#x27;t visible
- An issue where selecting a board template in some screen resolutions caused automatic deselecting, leaving a user unable to pick a template

## 1.64.24 - October 25, 2023

### Fixed
- an issue where the People Picker didn&#x27;t always store data correctly

## 1.64.23 - October 24, 2023

### Added
- Several CSS classes to the navigation elements to override the show/hide toggle

## 1.64.22 - October 11, 2023

### Added
- Widget variants can now have an icon representation instead of just a thumbnail

### Changed
- Improved widget details panel

### Fixed
- A bug where custom theme colors didn&#x27;t work correctly
- A bug where in the Teams client, the navigation bar wasn&#x27;t scrollable when there are lots of menu items

## 1.64.20 - October 05, 2023

### Fixed
- An issue where creating urgent messages fails in certain scenarios

## 1.64.19 - October 02, 2023

### Fixed
- Some smaller issues with the recently released urgent messages feature (wrong icon, missing sorting in drop-down list, unfiltered list of messages during onboarding, etc)
- A German translation that wasn&#x27;t correct

## 1.64.18 - September 11, 2023

Minor system update

## 1.64.17 - September 07, 2023

### Added

- A **new feature** that allows designated users to publish urgent messages to specific boards or to the entire organisation

## 1.64.16 - August 22, 2023

### Fixed
- An issue with a newer version of the installation package failing to load the Boards web part correctly

## 1.64.15 - August 18, 2023

### Added
- A **new feature** that allows users to update their profile right from their boards
- A warning message when admins leave the page without saving board configuration updates
- Searching for widgets is now possible on a widget&#x27;s subtitle
- Automatically filling the Ichicraft Product Key during subsequent installations within a single tenant

### Fixed
- An issue where the catalog of installable widgets wasn&#x27;t sorted alphabetically
- An issue where the buttons in the widget configuration panel were rendered on top of content
- An issue where a hex color in CSS wasn&#x27;t applied correctly in Teams
- An issue where board configuration cache invalidation didn&#x27;t work correctly in certain scenarios

## 1.64.14 - August 11, 2023

### Added
- Option to quickly access a widget&#x27;s admin configuration from a widget on a board using the widget&#x27;s context menu
- Browser check to warn a user that changes in board configuration might get lost when board updates aren&#x27;t saved yet

### Changed
- Minor updates to styling of widget&#x27;s context menu
- Changed positioning of Configuration and Trial message bars

### Fixed
- An issue where the web part wouldn&#x27;t render correctly when the (SP) page is in edit mode

## 1.64.13 - July 17, 2023

### Fixed
- An issue where the navigation panel sometimes closed automatically in Teams

## 1.64.12 - July 14, 2023

### Added
- The option to collapse the left navigation
- Some extra CSS override classes in the welcome message

### Changed
- Audience targeted widgets are no longer visible to visitors of a shared board who are not in the audience of that widget

### Fixed
- An issue where in some specific scenario, a non-owner of a shared board was able to update that board

## 1.64.11 - June 26, 2023

### Fixed
- An issue where in some scenarios the onboarding of new users was impossible due to a disabled &quot;Let&#x27;s get started&quot; button

## 1.64.10 - June 22, 2023

### Fixed
- An issue where failing to retrieve account creation date/time results in infinite loading board

## 1.64.9 - June 20, 2023

### Added
- Navigation policies (New Feature!) to specify the boards (personal + shared) that should be in a user&#x27;s navigation (only available if and when Shared Boards feature is active)

### Fixed &amp; Changed
- Many small fixes and improvements done with regards to UI (initial loading, switching back and forth between Ichicraft Boards and other SharePoint pages, the way that widgets appear and are

## 1.64.7 - May 24, 2023

### Fixed
- An issue where the people picker didn&#x27;t work correctly all the time
- An issue where the newly generated sppkg package included too many assets
- An issue where the newly generated sppkg package introduced an issue with conflicting React versions

## 1.64.6 - May 17, 2023

### Changed
- (non-functional) Upgraded underlying SPFx version to 1.17.2

### Changed
- Support for different language codes included that come from Teams
- Some updates under the hood to support other shapes of etags

## 1.64.4 - April 14, 2023

### Fixed
- an issue where the file picker sometimes falls behind another dialog

## 1.64.3 - April 12, 2023

### Fixed
- An issue where API permissions could no longer be requested from admin panel
- An issue with loading (very) old configurations

## 1.64.2 - April 06, 2023

### Fixed
- An issue with missing resource files

## 1.64.1 - April 06, 2023

### Added
- The option to onboard new users without showing a welcome message if no interaction is required
- Functionality to the File Picker control so it can be used by widgets properly
- The option for a user to completely reset a his/her profile (by using SHIFT key when board settings menu is open)

### Fixed
- An issue where no primary personal board was provisioned when the Personal Boards 

## 1.64.0 - March 17, 2023

### Added
- The ability to show multiple custom command bar buttons per widget

## 1.63.0 - February 15, 2023

### Added
- The ability to log additional user data as part of the Analytics feature
- More events related to recently added features to the Analytics feature

## 1.62.0 - January 27, 2023

### Fixed
- An issue where in some cases a pushed widget could not be resized when configuration dictates it should be able to do so
- An issue where in some cases a move lock appeared even though a pushed widget was allowed to be moved

## 1.61.0 - January 18, 2023

### Fixed
- An issue where the file picker navigation failes sometimes

### Fixed
- An issue where some configurations didn&#x27;t load correctly after previous release
- An issue where the file picker didn&#x27;t work correctly after previous release

## 1.59.0 - January 17, 2023

### Added
- You can now configure a custom theme to be used by Ichicraft Boards (includes dark mode!)

## 1.58.0 - December 20, 2022

### Changed
- Url to Ichicraft announcements updated to ichicraft.com domain

## 1.57.0 - December 19, 2022

### Added
- Ichicraft Boards announcements are now visible from within the product

### Fixed
- A small visual issue where some icons weren&#x27;t visible in dark mode

## 1.56.0 - December 15, 2022

### Changed
- Under-the-hood update where info about board type and user role is provided to widgets

## 1.55.0 - November 25, 2022

### Changed
- Removed last jsdelivr CDN pointers
- Removed redundant log messages

## 1.54.0 - November 23, 2022

### Added
- Board templates can now also be defined for shared boards
- Specify if widgets (variants) are available for either personal boards, shared boards, or both

## 1.53.0 - November 09, 2022

### Added
- Option to push a Shared Board to (groups of) users

## 1.52.0 - November 01, 2022

### Added
- It&#x27;s now possible for a user to change the order of boards in the left navigation

## 1.51.0 - November 01, 2022

### Fixed
- An issue where renaming or deleting a widget on a shared board caused an error in some cases

## 1.50.0 - October 31, 2022

### Added
- Introducing the first version of Ichicraft Board&#x27;s newest feature: Shared Boards!

## 1.49.0 - September 26, 2022

### Fixed
- An issue where pushed widgets were re-pushed after a user suffered from a connection error

### Fixed
- An issue where the (advanced) export / import feature fails in certain circumstances

## 1.47.0 - September 20, 2022

### Fixed
- An issue where the wrong current language was passed to a widget if that language wasn&#x27;t configured as a content language
- An issue where the confirmation dialog didn&#x27;t close after deleting a content language
- An issue where the API Permissions tab showed all variants of a widget type where only one would suffice to give the proper permissions

## 1.46.0 - September 20, 2022

### Changed
- Big under-the-hood update to prepare for separate licenses for product features including the upcoming feature &quot;Shared Boards&quot;

## 1.45.0 - September 08, 2022

### Fixed
- An issue where the background color of the header bleeds out when the web part is placed in a non full-width section

## 1.44.0 - September 05, 2022

### Added
- [#234] Some extra options to open urls in a dialog (used by widgets)

## 1.43.0 - August 26, 2022

### Fixed
- An error where the new category management feature causes an issue in some cases

## 1.42.0 - August 26, 2022

### Fixed
- An issue where the widget library throws an error

## 1.41.0 - August 25, 2022

### Added
- [#220] Improved ways to organize widgets using category sets and hierarchies
- [#219-1] When adding a widget it&#x27;s now visible which widgets are already on your board
- [#219-2] Adding multiple widgets is now easier for the end user
- [#219-3] Browsing the widget library is easier for users with new filter options

## 1.40.0 - August 25, 2022

### Fixed
- An issue where selecting an image in the file picker (from within settings panel) didn&#x27;t work correctly when using the checkbox to select a file

### Changed
- Prepared the internal file picker component so it can be used by widgets too. There&#x27;s now a function `openFilePicker` as part of the `WidgetContext` that can be used from within widgets.

## 1.39.0 - August 09, 2022

### Fixed
- [#232] An issue where fetching a user&#x27;s security groups could result in a fatal error in case local storage quota was exceeded

## 1.38.0 - July 19, 2022

### Fixed
- [#192] An issue where in rare cases the first name of a user could not be retrieved correctly and a weird message [object Object] is displayed instead

## 1.37.0 - July 18, 2022

### Added
- [#221] Ability to add subtitles to widgets, allowing for more distinguishable widget headers

## 1.36.0 - July 06, 2022

### Fixed
- [#214] An issue where sometimes category filters were visible that had no selectable widgets in them
- An issue where widget&#x27;s production script was always loaded before a widget&#x27;s script running in debug mode

## 1.35.0 - June 28, 2022

### Added
- Time-based analytics feature allowing events to be raised and sent to third party analytics tools like Google Analytics, Segment, CrazyEgg and many more using the [Analytics](https://getanalytics.io/) library

### Fixed
- A bug where icon buttons don&#x27;t work consistently in Teams and Viva Connections

## 1.34.0 - June 15, 2022

### Fixed
- An issue where 4-column layouts in SharePoint were no longer enforced correctly
- An issue where icon buttons in some occasions didn&#x27;t load in Teams

## 1.33.0 - May 27, 2022

### Fixed
- An issue where the WidgetBoard_Assets library was no longer visible in the Admin panel
- An issue where the title of a widget could grow out of the bounds of the header
- An issue where users from China were no longer able to use widget due to a CDN being blocked
- Other minor improvements

## 1.32.0 - May 12, 2022

### Added
- An alternative way to store board configuration to support large configurations (&gt; 1MB) (experimental feature for now)

## 1.31.0 - May 03, 2022

### Changed
- The way the widget board loads when configuration cache is available, speeding up initial load time considerably
- Added caching to profile picture, preventing a fresh fetch on each page load

## 1.30.0 - May 02, 2022

### Added
- An experimental feature to import and export board configuration to your local file system.

## 1.29.0 - April 27, 2022

### Fixed 
- A bug where widgets rerendered when moved around the grid
- A bug where resizing or dragging a widget with an iframe as content, sometimes caused the widget to lock in a strange place

## 1.28.0 - April 24, 2022

### Added
- A whole new design experience to Ichicraft Boards! Check the Design tab in the Board Adminsitration Panel for all the new options.

## 1.27.0 - March 24, 2022

### Added
- A temporary work-around to help users with an issue that occurs in older Viva Connections apps in Teams

## 1.26.0 - March 10, 2022

### Added
- The long awaited feature that allows a user to edit the title of a widget

## 1.25.0 - March 09, 2022

### Added
- A handy search box in the Add widget panel
- A handy search box in the Widgets maintenance panel

## 1.24.0 - February 14, 2022

### Changed
-  Replaced permission requirement User.ReadWrite.All with less privileged User.ReadWrite

## 1.23.0 - February 14, 2022

### Added
- Support for only making a widget variant available for new employees (to support onboarding scenarios)
- Some new properties and functions to the widget context object (for custom development)

### Fixed
- A bug where content languages weren&#x27;t displayed in board config panel but a spinner was shown instead
- A bug where sometimes a custom tooltip re-appeared unintentionally in the widg

## 1.22.0 - January 11, 2022

### Fixed
- A UI issue where the Save/Cancel buttons were hidden below the scroll in a large admin config panel
- A minor issue where detecting a user&#x27;s language in Teams didn&#x27;t work with &#x27;en-GB&#x27;

## 1.21.0 - November 11, 2021

### Changed
- Minor change in product name in sppkg package

## 1.20.0 - November 10, 2021

### Added
- Full support for <span style="color:white;background-color:black">&nbsp;dark&nbsp;</span> themes in MS Teams and SharePoint
- Name of editing board template to modal header
- Various new properties to `WidgetContext` for use in widgets

### Fixed
- A bug where pressing &lt;esc&gt; or clicking the "clear" icon in a search box resulted in an error


## 1.19.0 - October 20, 2021

### Changed
- Small (~10%) optimization in bundle size
- Upgrade to FluentUI version 8

### Fixed
- a bug where initial installation fails if a user doesn&#x27;t pick a single widget to install
- a faulty message to indicate that no board templates have been created yet

## 1.18.0 - October 15, 2021

### Fixed
- An issue where a pushed widget that was later removed from board configuration could break a user&#x27;s board
- An issue where in some cases exceptions didn&#x27;t show friendly error messages

## 1.17.0 - October 07, 2021

### Changed
- This version of the widget board supports V2 widget manifests. V2 introduces &#x27;externals&#x27;, allowing async loading and sharing of modules/libraries among widgets. Make sure you upgrade your widgets using [this wiki page](https://github.com/ichicraft/widgets-docs/wiki/Migrate-widget-to-Manifest-V2) to benefit from these optimizations.

## 1.16.0 - September 15, 2021

### Added
- New options in the so called &#x27;pushed widget&#x27; feature: it&#x27;s now possible to define if a pushed widget is _deletable_, _movable_ or _resizable_ by the user.
- An optional toggle in &#x27;board template&#x27; feature to disable strict audience mismatch warnings

## 1.15.0 - August 26, 2021

### Fixed
- A bug where the main user board layout gets messed up when an extra board is edited

## 1.14.0 - July 28, 2021

### Added
- All new Board Template editing experience

### Changed
- Minor update to Portuguese resources

## 1.13.0 - April 13, 2021

### Fixed
- Hopefully solved an issue where in rare cases the `pageContext` property of the web part context is `undefined`

## 1.12.0 - April 09, 2021

### Changed
- Various improvements to initialization of widget board (lower timeout, auto refresh once on error, etc.)
- New visualization of fatal error, introducing retry button and admin panel button

### Fixed
- A bug where the indicator of missing API permissions was no longer visible in admin panel

## 1.11.0 - March 25, 2021

### Added
- Option to use a 6 column layout in SharePoint on high resolution screens

### Changed
- Improved initialization of widget board with optional retries for service calls that sometimes fail
- Improved handling of user resetting his/her board by clearing all cache items

### Fixed
- A bug where sometimes the widget board stays empty when user&#x27;s groups failed loading
- A bug where a notification could grow beyond the board header's max width

## 1.10.0 - March 05, 2021

### Fixed
- Fixed an issue with z-indexes being too high for widget elements, causing stacking issues with new App Bar in SharePoint

## 1.9.0 - March 05, 2021

### Fixed
- Hotfixed an issue that could occur in browsers that don&#x27;t support customElements

## 1.8.0 - February 24, 2021

### Added
- Added additional static class names to allow CSS overrides of the board navigation (part of board header)
- Added `teamsSdk` and `userEmail` to `WidgetContext` which are now available for widgets

### Changed
- Moved &quot;Reset widget board&quot; from main command bar to new &#x27;Danger zone&#x27; in admin panel
- Renamed &quot;About&quot; to &quot;Registration&quot;
- Applied higher z-index (CSS) to &#x27;top&#x27; widgets to allow expansion over 'bottom' widgets
- Updated breakpoints in widget grid to prevent widgets from becoming too small (in width)

### Fixed
- Fixed minor issue with caching of debugging widget manifest

## 1.7.0 - February 03, 2021

### Added
- Posibility to target (variants of) widgets to specific audiences

### Changed
- Updates to Portuguese translations after review

## 1.0.0 - January 29, 2020
Initial release 🚀