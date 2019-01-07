Soon to be renamed "Shortcodes and Content"

**Before you start, you should be familiar with:**

- [ ] Starting new [child themes](Starting-a-New-Project)
- [ ] Our [Coding Standards](https://github.com/bu-ist/coding-standards)
- [ ] Copying [the Responsive test site](http://responsi.cms-devl.bu.edu/responsi/) to [your own site in NM](http://nm.cms-devl.bu.edu/wp-admin/network/sites.php?page=site-manager/clone-blog.php) to test your changes
- [ ] [SASS mixins and utilities](https://github.com/bu-ist/responsive-framework/wiki/SASS-Documentation) available to you in Responsive
- [ ] JavaScript functions available to you in Responsive
- [ ] [PHP functions](https://github.com/bu-ist/responsive-framework/wiki/PHP-Functions) available to you in Responsive

---

**In this document, we'll cover:**

- [What's available to you in the Responsive Framework](#whats-available-to-you-in-the-responsive-framework)
- [Content Patterns](#content-patterns)
  - [Long sections of content on a page](#long-sections-of-content-on-a-page)
  - [List all pages in a section](#list-all-pages-in-a-section)

---

#Content Patterns

##List all pages in a section

Use BU List Child Pages when you need a simple, unordered list of pages that live in the site. These pages **do not have to be visible to the navigation**.

**Common examples include:** Automatically generated links to archives

**Default example in the framework:**

**Usage:**

```html
[collapsible heading="Heading" elem="h3"]
Content
[/collapsible]
```

**Learn more:**
- [BU List Child Pages - Client-Friendly Documentation](http://www.bu.edu/tech/services/comm/websites/www/wordpress/management/shortcodes/#children)

##Long sections of content on a page

Use the BU Collapsible shortcode when you have long amounts of content that is clearly and easily divisible by headings on a page, and where it is more important a user is able to see the overview and get to specific information than it is to see all information at once.

**Common examples include:** Archived links organized by year, study abroad programs organized by country, classes organized by level (100, 200, etc.)

**Default example in the framework:**

**Usage:**

```html
[collapsible heading="Heading" elem="h3"]
Content
[/collapsible]
```

**Learn more:**
- [BU Collapsibles - Client-Friendly Documentation](http://www.bu.edu/tech/services/comm/websites/www/wordpress/management/shortcodes/#expand)
- [BU Front End Library Documentation](http://developer.bu.edu/webteam/developer/libraryframework/wordpress/plugins/bu-front-end-library/)

##Embedding content

####Maps

You have a couple of options here: [BU Maps](http://www.bu.edu/maps/docs/embedded/index.php) and [Google Maps](https://make.wordpress.org/support/user-manual/content/media/adding-media-to-your-pages-and-posts/embedding-media-from-other-sites/#html-embed-example-google-map). BU Maps tends to have better support for BU locations, and can support a multi-point map. Google Maps tends to have less information, which can be helpful if someone got overly enthusiastic about updating the information on BU Maps and now the popup takes up the entire window.

**Common examples include:** Showing the locations of dining halls across campus.

**Default example in the framework:**

**Usage:**

[Generate a shortcode using BU Maps](http://www.bu.edu/maps/docs/embedded/index.php) or paste your embed code into the Text section of your Wordpress page or post.

**Learn more:**
- [Embed a map with BU Maps](http://www.bu.edu/maps/docs/embedded/index.php)
- [Embed a map with Google Maps](https://make.wordpress.org/support/user-manual/content/media/adding-media-to-your-pages-and-posts/embedding-media-from-other-sites/#html-embed-example-google-map)

####Video (YouTube or BUniverse)

- BUniverse
- images and captions
- comments (hardly anyone uses these)
- Adding slideshows
- connecting profiles/other content in sidebars