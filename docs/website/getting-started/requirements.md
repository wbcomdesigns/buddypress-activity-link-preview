# Requirements

The plugin declares these minimums in its plugin header and readme.

| Requirement | Minimum |
|---|---|
| WordPress | 6.5 or higher |
| PHP | 8.1 or higher |
| Community platform | BuddyPress 12.0 or higher |

## Community platform dependency

The plugin header declares `Requires Plugins: buddypress`, so WordPress will not activate the plugin until BuddyPress is active. BuddyBoss Platform does not satisfy this: it has its own link previews. If BuddyPress is later deactivated or replaced by BuddyBoss Platform, the plugin registers no hooks and does nothing.

## Tested environment

- Tested up to WordPress 7.1.
- Tested with the BuddyX and Reign themes, and with Youzify.

## Translations

The plugin ships a POT template and translations for German, Spanish, French, Italian and Portuguese (Brazil). Right-to-left (RTL) stylesheets are included.
