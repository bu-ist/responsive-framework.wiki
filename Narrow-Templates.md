<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Narrow Templates](#narrow-templates)
  - [](#)
  - [](#-1)
  - [Shortcode](#shortcode)
    - [Attributes](#attributes)
    - [Examples](#examples)
      - [Option 1](#option-1)
      - [Option 2](#option-2)
      - [Option 3](#option-3)
  - [Overriding styles](#overriding-styles)
  - [Code Reference](#code-reference)
    - [Templates](#templates)
    - [Classes](#classes)
      - [`your_function_here()`](#your_function_here)
      - [`your_function_that_accepts_stuff( $yourStuff, $yourFancyStuff )`](#your_function_that_accepts_stuff-$yourstuff-$yourfancystuff-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Narrow Templates

By default, Responsive comes with several "narrow" templates. A narrow template is a template which is styled so that no matter what the default sidebar setting is for the site, the sidebar will go to the bottom of the page, and the content will be centered. This is a little different from the "no sidebars" template, and makes it a good choice for when you want the focus of the page to be text-heavy content, with minimal distractions. Responsive checks several different types of templates - single post templates, archive templates, and page templates - to determine whether to use the narrow styles or not.

![Narrow template vs. default template vs. no sidebars layouts](assets/Narrow-vs-Default-vs-No-Sidebars.jpg)

---

**Contents:**

Use the `doctoc /path/to/file` command to easily generate this from your final file. Don't have `doctoc`? [Install it here](https://github.com/thlorenz/doctoc).

- [Shortcode](#shortcode)
  - [Attributes](#attributes)
  - [Examples](#examples)
    - [Option 1](#option-1)
    - [Option 2](#option-2)
    - [Option 3](#option-3)
- [Overriding styles](#overriding-styles)
- [Code Reference](#code-reference)
  - [Templates](#templates)
  - [Classes](#classes)
    - [`your_function_here()`](#your_function_here)
    - [`your_function_that_accepts_stuff( $yourStuff, $yourFancyStuff )`](#your_function_that_accepts_stuff-$yourstuff-$yourfancystuff-)

---

## Default Settings

### Customizer

- In Customizer, new Responsive sites get the "Keep posts sidebar on bottom" setting. This setting is what enables the narrow template behavior across the site.
- Unchecking "Keep posts sidebar on bottom" makes narrow templates behave like default templates, inheriting whatever the sitewide sidebar setting is: left, right, or bottom.

### Narrow Templates

By default, the following templates and post types in Responsive are set to be narrow:

- Single posts
  - [Single Post] - [`single.php`](https://github.com/bu-ist/responsive-framework/blob/develop/single.php)
  - [Single Profile](http://responsi.cms-devl.bu.edu/kitchensink/profile/mike-burns/) - [`single-profile.php`](https://github.com/bu-ist/responsive-framework/blob/develop/single-profile.php)
- Archives
  - [Post Archive](http://responsi.cms-devl.bu.edu/kitchensink/news/) - [`single.php`](https://github.com/bu-ist/responsive-framework/blob/develop/single.php)
  - [Profiles Archive](http://responsi.cms-devl.bu.edu/kitchensink/profiles/) - [`archive-profile.php`](https://github.com/bu-ist/responsive-framework/blob/develop/archive-profile.php)
- Page Templates
  - [News Page Template](http://responsi.cms-devl.bu.edu/kitchensink/news/) - [`page-templates/news.php`](https://github.com/bu-ist/responsive-framework/blob/develop/page-templates/news.php)
  - [Profiles Page Template](http://responsi.cms-devl.bu.edu/kitchensink/plugins/profiles/) - [`single-profile.php`](https://github.com/bu-ist/responsive-framework/blob/develop/single-profile.php)

## Code Reference

When WordPress renders a page or post, Responsive adds some extra classes based on on what kind of post we're working with and whether or not it is narrow while going through the `r_container_inner_class()` filter. This is what gives the container either the `content-container` or `content-container-narrow` CSS class, and it's the `content-container-narrow` CSS class that gives the page the narrow style.

For the purposes of adding or removing that class in your child theme, you'll need to know what kind of template you're trying to modify (post, archive, or page template), and then use the right filter to add or remove your template, post type, or archive page from the supported templates array.

### Add or remove templates - Order of priority

Responsive checks if the page is narrow in this order.

- If the child theme or Customizer says not to show the posts sidebar on bottom, there will never be narrow templates on any page *except for calendar* regardless of what you do here.
- If the child theme or Customizer says you're using the bottom sidebar position, there will always be narrow templates on all pages *except for calendar* regardless of what you do here.
- The **calendar listing template** is never narrow, and the single calendar item page is always narrow. These are never editable because they have special styling, regardless of what you do here.
- Single Posts or Single Custom Post Types:

### Remove narrow templates

### Attributes

Please fill in basic descriptions of attributes.

* `yourAttr` - Basic description.
* `yourAttrWithOptions` - List the default. List options below.
	* `option1` - Link to the example.
	* `option2` - Link to the example.
	* `option3` - Link to the example.
* `yourAttrWithDefaultParam` - Basic description. List the default.

**Simple Example:**

```
Provide a basic code example.
```

> **Side note or extra information:** You can put any notes in blockquotes like this.

### Examples

#### Option 1

Your example here.

```
Provide a code example if applicable.
```

**Screenshot if applicable**

<img src="http://placehold.it/350x150">

#### Option 2

Your example here.

```
Provide a code example if applicable.
```

**Screenshot if applicable**

<img src="http://placehold.it/350x150">

#### Option 3

Your example here.

```
Provide a code example if applicable.
```

**Screenshot if applicable**

<img src="http://placehold.it/350x150">

## Overriding styles

If your plugin includes a custom stylesheet, document that here.

Document any additional breakpoints that do not follow [Responsive default](https://github.com/bu-ist/responsive-foundation/blob/master/css-dev/burf-base/_variables.scss#L42-L45). Additionally, if the styles are not mobile-first (for example - if you used `max-width` for any reason), document that here as well.

> **Side note about IE:** Make a note of lt-ie9 classes if necessary, or whatever you choose to do to deal with IE.

## Code Reference

### Templates

Document templates or includes in this section.

### Classes

Document any classes that are meant to be accessible to developers for theme development. Include examples and a brief explanation of the classes intended use.

If no classes are meant to be used by devs, make a note of it here so it's clear and provide your preferred alternative.

#### `your_function_here()`

Brief description of intended use.

```
Provide a simple code example of that use.
```

#### `your_function_that_accepts_stuff( $yourStuff, $yourFancyStuff )`

Brief description of intended use.

**Accepts:**

- `$yourStuff`: Provide a description of what this accepts.
- `$yourFancyStuff`: Provide a description of what this accepts. If it's complicated, provide an example.

**Example 1: Do something basic**

```
Provide a simple code example of that use.
```

**Example 2: Do something more complicated**

```
Provide a more complicated code example.
```