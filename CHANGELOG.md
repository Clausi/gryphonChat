# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.2] - 2026-12-23

### Changed

- Retail: updated for patch 12.1.7 (interface 120107).

### Fixed

- Blizzard menus (e.g. the damage meter dropdowns) could fail in combat with a secret value error
  after a dropdown in the channel names or chat alerts editor had been opened. These dropdowns are
  now own menus.
- The chat alerts and short channel names pages showed no saved settings on their first visit after
  login (empty checkboxes, dropdowns and keywords) until another page had been opened in between.

## [2.1.1] - 2026-11-28

### Fixed

- After the GryphonChat options page was shown, changing a Blizzard setting such as an action bar
  could taint Edit Mode, which then failed with errors (e.g. blocked target or focus actions, errors
  in the party frames). The options page now uses its own controls instead of Blizzard's settings
  list. Because of that, the settings search no longer finds the GryphonChat settings.

## [2.1.0] - 2026-11-25

### Added

- The whisper list also shows the other chat windows with unread messages, newest first with their
  number, and opens them with a click. These are the windows whose tab glows or counts messages
  through the chat alerts. The button next to the chat now also appears when only such a window has
  unread messages.

### Fixed

- Answering a whisper from another chat window ("Both" whisper mode) no longer causes a Lua error
  in the whisper list when the whisper partner's name is hidden by the game (e.g. in encounters).

## [2.0.0] - 2026-11-23

GryphonChat is now made for WoW Forever and Retail only. The Classic clients stay on version 1.4.0.

### Removed

- Support for Classic Era, Anniversary and MoP Classic: GryphonChat is made for WoW Forever and
  Retail. Version 1.4.0 is the last version for the Classic clients and stays available for them.

## [1.4.0] - 2026-11-23

Chat alerts for the chats you do not want to miss, and for keywords.

### Added

- Chat alerts, so messages in guild, officer, party, raid, instance and whisper chat are not
  missed. Per chat, and for keywords, you choose on the new options page "Chat alerts": the tab
  of a chat window in the background glows and shows the number of new messages (also while the
  tabs are faded out), a "New messages" line marks where they start, an arrow marks the messages,
  the message appears in the upper middle of the screen, and a sound plays (7 to choose from, plus
  the sounds other addons add through LibSharedMedia). A chat plays its sound only after it was
  quiet for a while (60 seconds by default, also own messages count), so a conversation alerts
  once; the keyword sound always plays.
  By default guild, officer, party, raid and instance chat let the tab glow, count and get the
  line. Keywords and the own name are shown in color in every chat; own keywords are set on the
  options page or with `/gryphonchat keywords add|remove <word>`. Own messages never alert.

## [1.3.0] - 2026-11-08

A list of the open whisper windows.

### Added

- Whisper list: while whisper windows are open, a button next to the chat lists them, newest first
  and with their unread messages. A click opens a window, and windows can be closed one by one, all
  read ones or all at once. The list cannot be opened in combat. It can be turned off in the options.

## [1.2.0] - 2026-11-06

Choose how the channel language looks.

### Added

- The look of the language after a short channel name can be chosen: "T (EN)", "T-EN", "T/EN" or
  "T [EN]", in the options or with `/gryphonchat channels language <style>`.

### Changed

- The language of a WoW Forever channel is in round brackets by default: "T (EN)" instead of
  "T [EN]".

## [1.1.0] - 2026-11-06

Shorter channel names for WoW Forever.

### Added

- The WoW Forever channel "Trade (Local)" has a default short name.
- Short channel names keep the language of a WoW Forever channel: "Trade - English 31" becomes
  "T [EN]". On by default, can be turned off in the options or with
  `/gryphonchat channels language off`.

## [1.0.0] - 2026-11-05

First stable release, with no changes to the addon since 0.5.0.

## [0.5.0] - 2026-11-03

Input history, link tooltips and a handier mouse wheel.

### Added

- The up and down arrow keys in the chat input line go through the input history without Alt, and
  the history (the last 32 lines) is kept across logouts and reloads. Both can be turned off in the
  options.
- Item, spell, quest, achievement and similar links in chat show their tooltip on mouseover. Can be
  turned off in the options.
- Shift + mouse wheel jumps to the first or last line of a chat window, Ctrl + mouse wheel scrolls
  a page. Optionally a chat window scrolls back to the newest line some time after the last mouse
  wheel scroll (off by default). Both in the options.

## [0.4.0] - 2026-10-30

Now for WoW Forever as well.

### Added

- Support for WoW Forever, in the same package as the other clients.

## [0.3.1] - 2026-10-27

Now on WoWInterface as well.

### Added

- Releases are also published on [WoWInterface](https://www.wowinterface.com/downloads/info27279).

## [0.3.0] - 2026-10-26

Now for WoW Retail as well.

### Added

- Support for WoW Retail, in the same package as the Classic clients. The "Copy chat" button sits
  at the bottom of the button bar next to the chat window there.
- Default short name for the Retail channel "Services" (S; German "Dienste" D, French "Services"
  S).

## [0.2.0] - 2026-10-25

Now for WoW Classic Era, Classic Anniversary and MoP Classic.

### Added

- Optional short channel names, e.g. "[1. General - Elwynn Forest]" becomes "[1. G]". Blizzard's
  channels have default short names (General G, Trade T, LocalDefense LD, WorldDefense WD,
  LookingForGroup LfG, GuildRecruitment GR), every channel can get an own one with
  `/gryphonchat channels set <channel|number> <short name>`. Turn it on per character with
  `/gryphonchat channels on`.
- Options page in the game settings (Esc > Options > AddOns > GryphonChat) for the automatic
  messages, the chat lines and the short channel names, also opened with `/gryphonchat options`.
  The short channel names can also be set in the chat settings (right click on a chat tab >
  Settings > GryphonChat).
- Support for WoW Classic Era and MoP Classic, in the same package as Anniversary.

## [0.1.0] - 2026-10-25

First release, for WoW Classic Anniversary.

### Added

- Web addresses in chat (`https://...`, `www....`) are clickable. A click opens a small dialog to
  copy the address with Ctrl+C.
- A button in the button bar of every chat window, including whisper windows, opens the whole
  content of that window as plain text to copy.
- `/gryphonchat lines <50-5000>` sets per character how many lines every chat window keeps
  (default 128, as in Blizzard's UI), which is also what the copy window can show.
- `/gryphonchat notify on|off` turns the automatic messages of the addon (e.g. on login) on or off
  for the current character.
- English, German and French translation.

[Unreleased]: https://github.com/Clausi/gryphonChat/compare/v2.1.2...HEAD
[2.1.2]: https://github.com/Clausi/gryphonChat/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/Clausi/gryphonChat/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/Clausi/gryphonChat/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/Clausi/gryphonChat/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/Clausi/gryphonChat/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Clausi/gryphonChat/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Clausi/gryphonChat/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Clausi/gryphonChat/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Clausi/gryphonChat/compare/v0.5.0...v1.0.0
[0.5.0]: https://github.com/Clausi/gryphonChat/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Clausi/gryphonChat/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/Clausi/gryphonChat/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Clausi/gryphonChat/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Clausi/gryphonChat/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Clausi/gryphonChat/releases/tag/v0.1.0
