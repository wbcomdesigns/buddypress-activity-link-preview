# Platform and Theme Compatibility

The plugin is designed to sit next to other tools that also build link previews, without producing two cards on the same post.

## BuddyPress

The plugin hooks the standard BuddyPress activity filters (`bp_get_activity_content_body` for posts and `bp_activity_comment_content` for comments). It should work with any properly coded BuddyPress-compatible theme.

## BuddyBoss Platform

This plugin is not for BuddyBoss Platform, and it is not needed there. BuddyBoss Platform has its own link previews in the composer and the feed. BuddyBoss is not BuddyPress, so WordPress will not activate this plugin on a BuddyBoss site, and a copy that was already active stays off.

## Youzify

If Youzify is active and its wall URL preview is enabled, or Youzify has already saved its own `url_preview` data for an activity, this plugin leaves the content alone so Youzify's preview is the only one shown. Turn the Youzify wall URL preview off and this plugin handles the card instead.

## Themes

The plugin has been tested with popular BuddyPress themes including BuddyX, Reign and Youzify. Because it hooks the standard activity filters rather than theme-specific markup, it does not depend on a particular theme. The preview stylesheet reads theme colour tokens and includes dark mode and RTL support.
