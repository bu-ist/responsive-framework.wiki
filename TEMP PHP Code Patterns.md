
# PHP

Before editing PHP in your themes, you should familiarize yourself with both [BU-specific PHP coding standards](https://github.com/bu-ist/coding-standards/blob/master/wordpress/README.md), as well the [Wordpress PHP Coding Standards](https://make.wordpress.org/core/handbook/coding-standards/php/) our standards are based on.

## PHP functions

See the [[Responsive Tools for PHP]] document for up-to-date information on PHP functions available to you.

## Add a new CSS or JS file to the theme

Add a new CSS or JS file using the register and enqueue Wordpress functions in `functions.php`.

> Don't be tempted to do this in `header.php`, or anywhere else. We'll make you fix it.

**Things to note:** Take care to register and enqueue in the proper part of the template (header or footer), as well as only where the script or CSS will be needed (on a particular template, or throughout the site). Be sure to check that what you need isn't already available on the [BU CDN](http://developer.bu.edu/webteam/developer/common-static-assets/).

**More information:** [`wp_register_script`](https://codex.wordpress.org/Function_Reference/wp_register_script), [`wp_enqueue_script`](https://codex.wordpress.org/Function_Reference/wp_enqueue_script)

## Create or customize a template

Create or customize a template when you need to change the markup on a page or throughout the site.

**Common examples include:** Adding a custom class to a page, creating a special page template, overriding markup on default templates

**Default examples in the framework:**

**Quick guide:**

- For overriding templates in the framework:
  - Find the template you want to override in the framework
  - Create a copy with your changes in the appropriate place in your theme files
- For custom templates not in framework:
  - [Create a new custom template](https://codex.wordpress.org/Page_Templates#Custom_Page_Template) in the `page-templates` folder.

**More information:** [Template files in child themes](https://codex.wordpress.org/Child_Themes#Template_Files), [Wordpress template hierarchy](http://wphierarchy.com/)

## Change the maximum number of allowed widgets

- Change the widget limits - https://github.com/bu-ist/responsive-framework/blob/develop/inc/extras.php#L139-L142

- Plugins:
  - Profiles
    - single profile
    - overriding profile formats

  - Taxonomies
    - single tax

  - Slideshow
  - Course Feeds
  - Publications or editorial … whatever it's called
  - BU Post details
    - thumbnail function

  - Calendar
    - overriding calendar formats