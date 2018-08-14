**Before you start, you should be familiar with:**

- [ ] [Responsive Framework PHP coding standards](https://github.com/bu-ist/coding-standards/blob/master/wordpress/README.md)
- [ ] [Wordpress PHP Coding Standards](https://make.wordpress.org/core/handbook/coding-standards/php/)

---

**This page contains PHP snippets for common needs in child themes:**

*While we make every effort to keep this up to date, please rely on the Reference links by each snippet for more information and the last word on how a snippet should be handled.*

**General Wordpress**
- [Add custom admin stylesheet](#add-custom-admin-stylesheet)
- [Add a new shortcode](#add-a-new-shortcode)
- [Add a new sidebar](#add-a-new-sidebar)
- [Remove the WYSIWYG editor](#remove-the-wysiwyg-editor)
- Add a link to the Wordpress Admin bar
- Add an admin notice
- Add a new image size

**Content Banner**
- [Remove a banner size from template](#remove-a-banner-size-from-template)
- [Add content banner support to a template](#add-content-banner-support-to-a-template)

**BU Slideshow**
- [Add a custom template](#add-a-custom-template)

**Course Feeds**
- Add a custom template

**BU Calendar**
- Add a custom display type

---

# Snippets:

Are you a Sublime Text user? Save your copy/paste fingers the workout and [use this set of awesome snippets instead](https://github.com/ashleykolodziej/BU-ST2-Snippets).

## General Wordpress

### Add custom Admin stylesheet

**Reference:**

* [`wp_register_style`](https://codex.wordpress.org/Function_Reference/wp_register_style) (Wordpress Codex)
* [`wp_enqueue_style`](https://codex.wordpress.org/Function_Reference/wp_enqueue_style) (Wordpress Codex)

```php
/* - - - - - - - - - - - - - - - - -
 Register and Enqueue Admin CSS

 This tells Wordpress admin to use a stylesheet in /r-r_customThemeName/admin/admin.css.
- - - - - - - - - - - - - - - - - */

add_action( 'admin_init', 'r_customThemeName_custom_admin_styles' );

function r_customThemeName_custom_admin_styles() {
	wp_register_style( 'admin-stylesheet', get_stylesheet_directory_uri() . '/admin/admin.css', '', RESPONSIVE_THEME_VERSION );
	wp_enqueue_style( 'admin-stylesheet' );
}
```

### Add a new shortcode

[Wordpress highly discourages using the `extract()` function](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#dont-extract). Here's how to build a shortcode without using extract. If you're using `extract()` in a shortcode, you'll need to change it to something similar to below. **Don't extract!**

**Reference:**

* [`add_shortcode`](https://codex.wordpress.org/Function_Reference/add_shortcode) (Wordpress Codex)

```php
/* - - - - - - - - - - - - - - - - -
 shortcodeName Shortcode

 Please provide a general description of your shortcode and link to docs here.
- - - - - - - - - - - - - - - - - */

add_shortcode( 'shortcodeName', 'r_customThemeName_shortcode_shortcodeName' );

function r_customThemeName_shortcode_shortcodeName( $atts, $content = "" ) {
	$atts = shortcode_atts( array(
		'attName' => 'defaultValue',
	), $atts );

	if ( [ 'attName' ] ) {
		$classes = $atts[ 'attName' ];
		$html = "<div class='$classes'>$content</div>";
	}

	return $html;
}
```

### Add a new sidebar

New sidebars require a function in `functions.php`, as well as a complimentary sidebar file in the root of your theme.

**Reference:**

* [`register_sidebar`](https://codex.wordpress.org/Function_Reference/register_sidebar) (Wordpress Codex)

```php
/* - - - - - - - - - - - - - - - - -
 Register Sidebars

 Don't forget to add a sidebar-sidebarName.php template
 for each sidebar you include here. Use this snippet to start
 that template:

 <?php if ( is_active_sidebar( "custom-sidebar" ) ): ?>
 <aside id="custom-sidebar" class="sidebar">
	 <?php dynamic_sidebar( "custom-sidebar" ); ?>
 </aside>
 <?php endif; ?>

 Please provide a general description of the sidebar purpose, where it will show up, and link to docs here.
- - - - - - - - - - - - - - - - - */

add_action( 'init', 'r_customThemeName_register_sidebars' );

function r_customThemeName_register_sidebars() {
	if ( function_exists( 'register_sidebar' ) ) {
		register_sidebar( array(
			'name' => 'Custom Sidebar',
			'id' => 'custom-sidebar',
			'description' => 'Add widgets here to appear in your Custom sidebar.',
			'before_widget' => '<div id="%1" class="widget %2">',
			'after_widget' => '</div>',
			'before_title' => '<h3>',
			'after_title' => '</h3>',
		) );
	}
}
```

### Remove the WYSIWYG editor

This snippet removes the Wordpress editor and BU Slideshow support (which you'll need to do if you disable the editor and you're using that plugin on that page template). You can also use this to remove other items covered by [`remove_post_type_support()`](https://codex.wordpress.org/Function_Reference/remove_post_type_support).

**Reference:**

* [`remove_post_type_support`](https://codex.wordpress.org/Function_Reference/remove_post_type_support) (Wordpress Codex)

```php
/* - - - - - - - - - - - - - - - - -
 Remove Editor / BU Slideshow support

 Please provide a general description of what templates this will affect and why.
- - - - - - - - - - - - - - - - - */

add_action( 'init', 'customThemeName_remove_support', 110 );

function customThemeName_remove_support() {
	if( !is_admin() ) {
		return false;
	} else {
		$post_id = $_GET['post'] ? $_GET['post'] : $_POST['post_ID'];
		// Make sure this is a number
		$safe_post_id = intval( $post_id );

		if ( $safe_post_id == get_option( 'page_on_front' ) ) { // Checking if front page
			// remove_post_type_support( 'page', 'editor' ); // Remove Wordpress WYSIWYG
			// remove_post_type_support( 'page', 'bu_slideshow' ); // Remove BU Slideshow support
		}
	}
}
```

## Content Banner

### Add content banner support to a template

Use this snippet to add custom templates to `AllowedTemplates`.

**Reference:**

* [Content Banner Documentation](http://developer.bu.edu/webteam/developer/libraryframework/wordpress/plugins/content-banner/) (developer.bu.edu)
* [Content Banner Plugin](https://github.com/bu-ist/content-banner) (GitHub)

```php
/* - - - - - - - - - - - - - - - - -
 Add Content Banner support to custom templates

 Please name the pages being added here.
- - - - - - - - - - - - - - - - - */

if ( class_exists( 'AllowedTemplates' ) ) {
	if ( ! isset( $banner_templates ) ) {
		$banner_templates = new AllowedTemplates();
	}

	$banner_templates->register( array(
		'page-templates/yourCustomTemplateHere.php',
	) );
}
```

### Remove a banner size from template

Use this snippet to remove a banner position from a template.

**Reference:**

* [Content Banner Documentation](http://developer.bu.edu/webteam/developer/libraryframework/wordpress/plugins/content-banner/) (developer.bu.edu)
* [Content Banner Plugin](https://github.com/bu-ist/content-banner) (GitHub)

```php
/* - - - - - - - - - - - - - - - - -
 Deregister Content Banner Position

 This tells Wordpress to remove a banner position based on a template type.
 Please provide a general description of what templates this will affect and why.
- - - - - - - - - - - - - - - - - */

add_action( 'admin_head', 'r_customThemeName_manage_content_banners' );

function r_customThemeName_manage_content_banners(){

	/* Remove pageWidth and contentWidth from template */
	$template_slug = get_page_template_slug( $post->ID );

	if( $template_slug === 'page-templates/landing-page.php'  ){
		if( function_exists( 'bu_unregister_banner_position' ) ) {
			bu_unregister_banner_position( 'pageWidth' );
			bu_unregister_banner_position( 'contentWidth' );
		}
	}
}
```

## BU Slideshow

### Add a custom template

There's a couple of parts at play here. You need to tell BU Slideshow there is a template to add, define what markup that template should have, and optionally set an image size for Wordpress to pull and crop (if necessary) for you. That prevents the nasty situation where you want, say, a square, but someone else uploads a long and skinny vertical portrait and you don't have a way to deal with it. Looks long, but it's actually not bad.

This is just one example of how you can use the data stored in a `BU_Slide` object - [see an example object here](https://github.com/bu-ist/bu-slideshow/wiki/Actions-&-Filters#bu_slideshow_slide_html) - but there's plenty more you can do with that info. Here is a general pattern for getting at that data:

```php
$slide->caption['title'] // BU_Slide Object->variable['somethingInVariableArray']
$slide->image_id // BU_Slide Object->variable
```

**Reference:**
* [`bu_slideshow_slide_templates`](https://github.com/bu-ist/bu-slideshow/wiki/Actions-&-Filters#bu_slideshow_slide_templates) (GitHub)
* [`bu_slideshow_slide_html`](https://github.com/bu-ist/bu-slideshow/wiki/Actions-&-Filters#bu_slideshow_slide_html) (GitHub)

```php
/* - - - - - - - - - - - - - - - - -
 Add BU Slideshow Custom Template

 Please provide a general description of what this
 template is for and where it is used.
- - - - - - - - - - - - - - - - - */

add_filter('bu_slideshow_slide_templates', 'r_customThemeName_slideshow_add_templates' );

function r_customThemeName_slideshow_add_templates( $templates ) {
	$templates['custom-template'] = array(
			'name' => 'Custom Template',
			'custom_fields' => array(
			'custom_field_name' => array(
				'type' => 'text',
				'label' => 'Custom Text Field',
				),
			)
		);
	return ;
}

/* - - - - - - - - - - - - - - - - -
 Markup for BU Slideshow Custom Template

 BU Slideshow has a known issue where the plugin's JS uses the
 tallest of all items in all slides to determine the height
 that is set on the slideshow. This is great for slideshows
 with just an image in them, but when a single slide has multiple
 items - as we do here - it won't take into account the TOTAL of
 all items in a slide, which is a problem on mobile devices where
 those items will likely stack on top of each other. There is
 no planned fix for this.

 The way around this is to add a wrapper around everything -
 in this case, the custom-template-wrap class - and set a
 clearfix on custom-template-wrap in your CSS if you're floating
 items in your slide. That gives the JS an item that takes
 into account the height of ALL items in the slide correctly,
 and sets the height of the slideshow to that.

 If there's anything else we need to know about your custom
 template, note it here.
- - - - - - - - - - - - - - - - - */

add_filter( 'bu_slideshow_slide_html', 'r_customThemeName_slide_apply_template', 10, 2 );

function r_customThemeName_slide_apply_template( $html, $slide ){
	if( "custom-template" == $slide->template_id ) {
		$yourImage = wp_get_attachment_image( $slide->image_id , slideshowCustomImageSize );
		$yourTitle = $slide->caption['title'];
		$yourCaption = $slide->caption['text'];
		$yourLink = $slide->caption['link'];
		$yourCustomText = $slide->custom_fields['custom_field_name'];

		$output =  "<div class='custom-template-wrap'>"; // JS wrapper fix - see comment above, do not remove
		$output .= "<div class='custom-template-image'>$yourImage</div>";
		$output .= "<div class='custom-template-panel'>";
			$output .= "<h3>$yourTitle</h3><p>$yourCaption</p>";
			$output .= "<a href='$yourLink' class='button'>$yourCustomText</a>";
		$output .= "</div>";
		$output .= "</div>"; // End JS wrapper fix
		return $output;
	}
	return $html;
}

/* - - - - - - - - - - - - - - - - -
 BU Slideshow Custom Template Image Size

 If the image doesn't fit this size, Wordpress will crop
 it down so that it does - that way, you're not pulling
 a giant image every time. You should set this to the
 largest dimensions you will need for your design.

 It's optional, but a good thing to set so you only pull
 as much image as you need. Wordpress only generates new
 thumbnails for new uploads, so this won't work for old
 images that were already part of the media library
 before adding this.
- - - - - - - - - - - - - - - - - */

add_image_size( 'slideshowCustomImageSize', 500, 500, true );
```