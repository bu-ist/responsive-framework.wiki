# Flexi Migrations

Responsive Framework introduces a number of changes from its predecessor:

- All brand logic has been moved to a standalone [BU Branding](https://github.com/bu-ist/bu-branding/)
 plugin.
- Management for Utility and Footer menus has moved from the Link Lists plugin
 to the built-in Custom Menus.
- The Contact form is now managed via Gravity Forms
- Theme configuration has moved to the Customizer

Due to changes in page template names, sidebars, options and post meta keys,
an automated migration routine has been created. This routine runs whenever a
site's theme is switched from Flexi Framework to Responsive Framework (in an
`after_theme_switch` hook, which runs on the first request AFTER the theme has
been switched).

Here's what get's migrated:

## Contact Form

A new Gravity Form is created ("Contact Form"). If a "Contact Us" template
exists, the post content will be replaced with a shortcode referencing the new
form, and any existing notification e-mail addresses will be added to the form.

## Sidebars

The primary and profiles sidebars have been renamed. They are mapped and
migrated appropriately.

## Page Templates

The Calendar, News and No Sidebars template have direct mappings in Responsi,
but are named differently. The "Blank Canvas" and "Window-width, no title, no
sidebar(s)" are mapped to the "No Sidebar" template. The "Page-width, no
title", "Contact Us" and "Glossary" templates are mapped to the default
template.

## Banner Positions

Banner positions are the same, but have been renamed for consistency with
current code conventions. (content-width -> contentWidth, page-width ->
pageWidth, window-width -> windowWidth).

## Utility Menu

Existing utility menus that are NOT in HTML mode are converted to custom menus
and assigned to the new Utility menu location.

## Footer Menu

Existing footer menus that are NOT in HTML mode are converted to custom menus
and asigned to the new Footer menu location.

## Display Options

Post meta display options (to toggle visibility of categories, tags and author)
are the same but have been renamed.

## Alternate Footbars

Alternate footbars are the same as well, but the option name has been updated.

## Plugins

If the Sharedaddy plugin is activated, it is deactivated. The BU Sharing plugin
is activated regardless.

Much of the migration logic actually lives in the Site Manager plugin, and is
documented in [that Wiki](https://github.com/bu-ist/site-manager/wiki/Updates-to-support-Responsive-Framework).