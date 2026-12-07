## 1.12.0 - December 07, 2026

### Changed
- The widget's settings now use Bloom Intranet's new settings layout, and changing the board's theme updates the widget without reloading it.

### Fixed
- The Copilot chat no longer stays on its loading placeholder for about 20 seconds after signing you in.

## 1.11.0 - October 29, 2026

### Changed
- Portuguese translations now use European Portuguese terms throughout, matching Microsoft's own pt-PT wording.

### Fixed
- The Copilot chat no longer takes keyboard focus away from the user after each answer.
- Copilot's own interface text now loads in the user's language instead of always showing in English.

## 1.10.0 - September 29, 2026

### Changed
- The Copilot widget follows the Copilot integration in the Bloom Intranet admin center. When the integration is switched off, or you are not one of its Copilot users, the widget says so instead of showing the chat, and the buddy no longer opens Copilot.

### Fixed
- The Copilot chat no longer waits 20 seconds before it loads the first time it is opened on a page, which mostly happened after clearing the browser cache.
- In Teams, a Copilot chat opened after the first one on a page no longer goes white while it loads.
- On iOS, the page no longer zooms in when you type in the Copilot chat.
- The prompts button in the Copilot panel no longer appears for Copilot Studio agents, which cannot take prompts from it.

## 1.9.0 - September 10, 2026

### Added
- Swedish 🇸🇪, Danish 🇩🇰, Norwegian 🇳🇴, Finnish 🇫🇮 and Turkish 🇹🇷 language support.

### Changed
- In a short widget, where the introduction header is hidden, the top padding is reduced so more of the conversation fits.
- Dutch 🇳🇱 texts now address you informally and use consistent wording throughout.
- Various under-the-hood updates to keep the widget current with the platform.

## 1.8.0 - August 25, 2026

### Added
- Bloom Groups can now be selected in the widget's people and group pickers.

### Changed
- Language files are now loaded on demand instead of being bundled with the widget, reducing its download size.

### Fixed
- The Copilot chat no longer stays blank when it fails to load; it now retries and recovers instead of getting stuck.

## 1.7.0 - August 07, 2026

### Added
- Hungarian, Romanian and Simplified Chinese translations

### Changed
- Improved UI

## 1.6.0 - May 11, 2026

### Added
- Custom prompts for file-based agents
- Toggle for using built-in prompts from file-based agents

### Changed
- Reduced JavaScript bundle size
- Removed redundant caching logic
- Improved UI of prompt layout

### Fixed
- CSS styling overrides in Copilot embed

## 1.5.0 - February 24, 2026

### Added
- Input support for prompts
   - Format your prompt input between square brackets like so: Summarize this document: [file]
   - The prompt will be presented like this: Summarize this document: **file**
   - When the user clicks on the prompt, they will be asked to complete it first, before it is executed.

### Fixed
- Pay-as-you-go licensing check in Microsoft Teams client &amp; web for SharePoint agents

## 1.4.0 - October 16, 2025

### Added
- Support for longer instructions for prompts
- Descriptions for prompts, displayed as a tooltip when hovering over them

### Changed
- Validate Copilot license when running in MS Teams
- Improved UI for chat and prompts

### Fixed
- An issue where the Copilot agent timed out when missing data from cache (now triggers an automatic reload)
- Chat inline suggestions menu overflowing outside the widet

## 1.3.0 - October 03, 2025

### Changed
- Widget is refactored to use centrally provided logging components.

## 1.2.0 - September 01, 2025

### Changed
- Increased widget&#x27;s max width from 2 to 6 columns
- Our monitoring services now support tracking over ichicraft.com domain

## 1.1.0 - August 19, 2025

### Added
- Tooltips for widget permissions

### Changed
- Removed Copilot license check, because we cannot validate the pay-as-you-go license model
- Removed User.Read permission

### Fixed
- Missing translations in default widget description

## 1.0.0 - August 18, 2025

Initial release 🚀