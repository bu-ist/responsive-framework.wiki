**Before you start, you'll need:**

- [ ] A shiny new [child theme](Starting-a-New-Project)
- [ ] Solid knowledge of our [PHP Coding Standards](https://github.com/bu-ist/coding-standards/blob/master/wordpress/README.md)

---

**Available templates to override:**

- [Global](#global)
- [Navigation](#navigation)
- [Pages](#pages)
- [Posts](#posts)
- [Profiles](#profiles)

---
**Common templates to add:**

- [Front Page (Home Page)](#front-page-homepage)

---

# Template structure in Responsive

Responsive uses [template parts](https://codex.wordpress.org/Function_Reference/get_template_part) to make it easier for you to customize sections of Responsive in your child theme and to better reuse code. That means that **it's not always best to override the entire template as you normally do in child themes**. First, look for a template part that you can override and see if that fits your needs. If so, override that. If not, go ahead and override the template itself - just be aware you might have to override other things elsewhere throughout the theme too.

A common example is changing the layout of a site's navigation to show a custom mega menu, such as on the [College of Communication website](http://www.bu.edu/com/). You know that is kept in `header.php`, so you may be tempted to just override the whole header template file. Don't do it! There are four template parts you can override just for this purpose - select the one that fits your needs best, and then override that. In COM's case, we used `template_parts/header.php` to override the default navigation layout and put in custom functionality.

Keep this hierarchy in mind as you work on your theme. The higher up in the hierarchy you go, the more likely you'll have to make multiple changes on multiple templates... and the more likely something will surprise you later when you're about to launch. If you do override a template, be careful to check and make sure other templates behave the way you intend them to as well.

# Available templates to override:

## Global
- Site header: `header.php`
- Site footer: `footer.php`
	- Footer Sidebar: `sidebar-bottom.php`
- 404 page: `404.php`
- Access Restriction: `no-access-bumc.php`, `no-access.php`
- Search Results: `search.php`
	- Nothing Found: `template-parts/content-none.php`

## Navigation
- Default Layout: `template-parts/header.php`
- No Navigation Layout: `template-parts/header-noNav.php`
- Side Navigation Layout: `template-parts/header-sideNav.php`
- Top Navigation Layout: `template-parts/header-topNav.php`
	- Search Form Content: `searchform.php`

## Pages
- Default Page: `page.php`
	- Default Page Content: `template-parts/content-page.php`
	- Default Sidebar: `sidebar.php`
- No Sidebars Page: `page-templates/no-sidebars.php`
- Calendar List and Single Calendar Item: `page-templates/calendar.php`
	- Calendar Sidebar: `sidebar-calendar.php`

## Posts
- News Listing: `page-templates/news.php`
	- News Listing Content: `template-parts/content-news.php`
- Single Post Template: `single.php`
	- Single Post Content: `template-parts/content-single.php`
	- Comments Template: `comments.php`
	- Posts Sidebar: `sidebar-posts.php`
- Posts Archive: `archive.php`
	- Archive Content: `template-parts/content.php`
- Blog Posts Index: `home.php`

## Profiles
- Page Templates: Wrap around content templates below.
	- Listing Template: `page-templates/profiles.php`
	- Archive Template: `archive-profile.php`
	- Individual Profile Template: `single-profile.php`
		- Profiles Sidebar: `sidebar-profiles.php` *Applies to all individual profile templates*
- Content Templates: Used in all places these profile types are called, including page templates and within shortcode templates.
	- Individual Profile Content: Default `template-parts/content-profile.php`
	- Individual Profile Content: Advanced `template-parts/content-profiles-advanced.php`
	- Individual Profile Content: Mini `template-parts/content-profiles-mini.php`
- Shortcode Templates: Used with the [`[bu_list_profiles]`](http://www.bu.edu/tech/services/comm/websites/www/wordpress/how-to/profiles/#attachment_55040) shortcode.
	- Listing Format Wrapper: Advanced `bu-profiles-advanced.php`
	- Listing Format Wrapper: Basic `bu-profiles-basic.php`
	- Listing Format Wrapper: Mini `bu-profiles-mini.php`


---

# Common Templates to Add:

## Front-Page (Homepage)
1. Go to your site's `Settings` -> `Reading` and pick your *Static Front Page*.
2. In your theme, add a root-level file called `front-page.php`. Typically you can duplicate `page.php`  (or copy it from Responsive Framework) and rename it.
3. In `front-page.php`, edit the "template part" line to say `<?php get_template_part( 'template-parts/content', 'front' ); ?>
4. Add a file called `content-front.php` into your `template-parts` directory. Typically you can duplicate `content-page.php` (or copy it from Responsive Framework) and rename it.
5. Now you can go about customizing `content-front.php` as you normally would.
