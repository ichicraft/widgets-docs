## 1.64.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.

## 1.63.0 - October 29, 2026

### Added
- Users can ask Copilot about a news post.
- Ask Copilot about the latest news from the widget header.
- Admins can switch Copilot on or off for the widget and define the prompts users are offered, about a post or about the news feed.
- Users can add their own Copilot prompts in the widget's settings.
- Right-clicking a news post now offers Open post and Open in new window, and Ask Copilot where Copilot is available.

### Changed
- "Show all" now shows Tags, posts and Copilot side by side in a wider dialog. The Tags column can be collapsed and stays collapsed the next time it opens.
- "Show all" now offers tag filters on tablets and phones too, where they filter the list as they do on larger screens.
- Updated the news carousel.

## 1.62.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- The click behaviour settings call the product Bloom Intranet instead of Ichicraft Boards.
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

### Fixed
- Counts are shown correctly again in Polish 🇵🇱 and Romanian 🇷🇴.

## 1.61.0 - August 25, 2026

### Added
- Bloom Groups can now be selected in the widget's people and group pickers.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

## 1.60.0 - August 10, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations
- Website url for Admin Center

## 1.59.0 - April 02, 2026

### Fixed
- Comments should now load more consistently

## 1.58.0 - April 01, 2026

### Changed
- Add additional logging to when comments failed to load

## 1.57.0 - March 26, 2026

### Added
- News articles display a comment count
- Users are notified of new comments on articles rendered by the widget
- Users can open a panel showing an overview of read and unread comments, including replies

### Changed
- Migrated to the new caching framework for improved performance, reliability, and load times

## 1.56.0 - February 25, 2026

### Fixed
- Carousel no longer automatically resets to first slide after new content is loaded

### Changed
- To reduce bandwidth used by the widget, article images are only loaded once the carousel slide they&#x27;re on becomes visible

## 1.55.0 - January 21, 2026

### Fixed
- The new term filter no longer causes an exception when no preselected terms are set

## 1.54.0 - January 20, 2026

### Fixed
- Including many sites in the query no longer causes the widget to complain about too many tags selected

## 1.53.0 - January 12, 2026

### Fixed
- Fix vertical responsiveness in &#x27;side-by-side&#x27; layouts

## 1.52.0 - January 12, 2026

### Added
- Gathering of news items based on term sets
  - Configure term sets in the Admin Config using managed properties
- Gathering of news items over all accessible sites (instead of selecting specific sites)
- Users can filter news items using the configured term sets (Tags)
  - Select tags you always want to filter on through the User Config
  - Further refine your filters through the &quot;Show All&quot; overview dialog (these are not persisted)
- Display of tags on news items

### Changed
- Improved UX of entire widget




## 1.51.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.50.0 - October 01, 2025

### Changed
- Articles are now rendered primarily left to right instead of top to bottom

## 1.49.0 - September 08, 2025

### Changed
- The side-by-side layout now shows the author/owner specified in the news article’s header, rather than always displaying the original article creator.

## 1.48.0 - September 01, 2025

### Fixed
- Rendering issue with info tooltips

### Changed
- Our monitoring services now support tracking over ichicraft.com domain

## 1.47.0 - August 26, 2025

### Fixed
- Widget no longer tries to do exception logging in scenarios where the widget is already unmounted

## 1.46.0 - July 10, 2025

### Added
- Site labels can now be configured with custom colors on a per-site basis

## 1.45.0 - June 19, 2025

### Added
- Italian 🇮🇹 translations added, allowing Italian-speaking users to navigate and use the software in their native language.

## 1.44.0 - May 21, 2025

### Fixed
- The widget no longer incorrectly displays “no sites selected” when no news articles are available

## 1.43.0 - April 24, 2025

### Changed
- Improved UI for small news tiles in the Tiles (Hero) layout

## 1.42.0 - March 05, 2025

### Added
- Color slot support
- New color fields for Text and Subtext in the Tiles layout

### Changed
- UI improvements for site labels and news preview

## 1.41.0 - February 19, 2025

### Added
- Polish 🇵🇱 translations added, allowing Polish-speaking users to navigate and use the software in their native language
- Person detail cards added to user picker controls used in widget settings

### Changed
- Various under-the-hood performance updates 

### Fixed
- An issue where external users with capital &#x27;#EXT#&#x27; in their username weren&#x27;t correctly recognized as external

## 1.40.0 - September 24, 2024

### Fixed
- An issue where news articles that use SharePoint stock images, didn&#x27;t render acceptable thumbnails

## 1.39.0 - September 18, 2024

### Changed
- Improved refreshing news articles in background
- Improved logging


## 1.38.0 - September 13, 2024

### Changed
- Improved German translations
- Improved admin panel readability
- Improved image quality of news article thumbnails

## 1.37.0 - May 23, 2024

### Changed
- Followed sites are now cached for 15 minutes (instead of 24 hours)

## 1.36.0 - May 06, 2024

### Added
- CSS classes to style the site button and author label

### Changed
- Minor UI improvements

## 1.35.0 - April 26, 2024

### Changed
- Improved UI for dialogs and news items

## 1.34.0 - April 05, 2024

### Added
- A Show More button in the header, giving access to an archive of news articles

## 1.33.0 - April 05, 2024

### Added
- Automatically including news articles from all sites that are associated to a SharePoint hub site
- Filtering news articles on certain managed properties, both globally across the entire widget, or specifically for news coming from certain sites
- Possibility to render a &quot;Show all&quot; link in the widget header
- Showing more details of a news article like the author and a snippet of the article

### Changed
- Rendering of the Side-by-side view is updated, with the option to render one item as a &#x27;top story&#x27;

## 1.32.0 - March 27, 2024

### Changed
- Upgraded Fluent UI 8 dependency to match version used by Boards Core

### Fixed
- An issue where failing to store news articles in browser cache causes the widget to render an error

## 1.31.0 - February 08, 2024

### Changed
- Improved translations (FR)

## 1.30.0 - January 09, 2024

### Fixed
- An issue where an embedded new article would disappear when scrolling
- Potential vulnerable dependencies in package.json

## 1.29.0 - December 22, 2023

### Fixed
- An issue where duplicate diagnostics were logged

## 1.28.0 - December 13, 2023

### Changed
- Internal refactoring of logging logic


## 1.27.0 - December 11, 2023

### Changed
- The widget now uses higher resolution images for news articles

## 1.26.0 - November 30, 2023

### Changed
- Optimization of widget script bundle size

## 1.25.0 - November 23, 2023

### Fixed
- Slow initial loading time
- Removed icon thumbnail image

## 1.24.0 - November 13, 2023

### Changed
- Implemented retrying fetching news articles on sporadic API errors

### Added
- Auto refreshing is now available, making sure items keep updating in the background when window is open for a longer period of time



## 1.23.0 - November 08, 2023

### Fixed
- An issue where once boosted news articles were no longer visible in certain configurations

## 1.22.0 - November 02, 2023

### Changed
- Sites now display the Site logo thumbnail instead of the Site logo
- News posts now use a different thumbnail url, resulting in higher resolution images in most cases

## 1.21.0 - October 11, 2023

### Added
- News preview in admin config
- Option to change the overlay color and opacity

### Changed
- Improved UX of user picker fields
- Empty widget now shows thumbnail icon

## 1.20.0 - October 02, 2023

### Added
- Autoplay on slides
- Audience mechanism on selected sites
- Expanded push mechanism on selected sites
- Ability for users to manage their own sites

### Changed
- Improved news post rendering
- Improved overall UI and UX
- Improved site selection functionality
- Sites now display their own icon
- Simplified followed sites feature

## 1.19.0 - September 01, 2023

### Changed
- Site titles in news items are now clickable and navigate to appropriate site

### Fixed
- An issue where searching for sites in the followed sites picker resulted in endless refreshes
- An issue where in a specific scenario, news items could show up twice in the widget

## 1.18.0 - August 22, 2023

### Fixed
- An issue with error handling for News article thumbnails
- Unnecessary use of the date-fns package

## 1.17.0 - August 14, 2023

### Added
- Number of views per article
- A new &#x27;Open in new window&#x27; button from within a dialog
- An animation when hovering over an article

### Changed
- The number of articles placed on a grid row, offering more space for articles
- Small visual improvements

### Fixed
- A bug where sometimes the recent sites can&#x27;t be loaded in the Create News Post dialog

## 1.16.0 - July 11, 2023

### Added
- Support for SharePoint audience targeting
- Possibility to create new news articles straight from the widget header
- Support for the Repost Page content type (news from external sources)

### Changed
- Carrousel is updated to reflect new style

## 1.15.0 - December 15, 2022

### Changed
- Allow Shared Board owners to specify the sites that serve as news source for the widget


## 1.14.0 - November 11, 2022

### Changed
- Greatly improved the loading speed of the widget

## 1.13.0 - September 02, 2022

### Added
- [#239] Support for boosted news articles
- Optional click event tracking for Boards Analytics feature

## 1.12.0 - June 17, 2022

### Fixed
- An issue where (hub) site navigation was visible when viewing a news article in the lightbox
- An issue where filtering for items coming from the root site also included news articles from other sites
- An issue where adding sites to followed sites didn&#x27;t clear local cache of followed sites immediately

## 1.11.0 - May 17, 2022

### Changed
- Reverted API permissions again to Sites.Read.All since we no longer use Graph API to follow/unfollow but use SharePoint Social API instead

### Fixed
- An issue caused by the SharePoint API and the Graph API returning inconsistent lists of followed sites

## 1.10.0 - May 11, 2022

### Fixed
- Revert required API permission level to Sites.ReadWrite.All because (un)following sites requires these permissions

## 1.9.0 - April 24, 2022

### Added
- All new design for this widget that goes along nicely with the new design for Ichicraft Boards

## 1.8.0 - November 10, 2021

### Added
- Full support for <span style="color:white;background-color:black">&nbsp;dark&nbsp;</span> themes in MS Teams and SharePoint

## 1.7.0 - October 25, 2021

### Fixed
- An issue where clearing the search box in the configuration panel resulted in an error

## 1.6.0 - October 07, 2021

### Changed
- `72%` optimization in bundle size due to use of external modules
- Upgraded underlying Fluent UI component library from version 7 to 8

## 1.5.0 - August 25, 2021

### Updated
- Improved search experience when adding sites to configured source sites

## 1.4.0 - April 19, 2021

### Fixed
- Fixed a bug where news articles wouldn&#x27;t open in a dialog in MS Viva Connections

## 1.3.0 - March 12, 2021

### Fixed
- Fixed a bug where opening items from other domains (in multi-geo setup) in a dialog resulted in an error

## 1.2.0 - March 12, 2021

### Added
- Support for Multi-Geo tenants
- Support for mult-language content

### Changed
- Improved error handling and exception logging
- Updates in Portuguese resources after review

### Fixed
- Minor bug where essential/pushed sites were in some scenarios also rendered as followed sites in user config

## 1.0.0 - March 16, 2020
Initial release 🚀