# Loading Modernizr in the Footer

By default, Modernizr is loaded in the site's `<head>` tag. This is for a few
reasons.

1. the `html5shiv` which is required for using HTML5 elements in <= IE8 must be
 executed before IE finds one of those tags in the HTML.
1. Any styling hooks you have based on Modernizr's classes may cause a FOUC if
 Modernizr is executed lazily.

More info can be [found on the Modernizr repo](https://github.com/Modernizr/Modernizr/issues/878#issuecomment-41448059).

If there is a valid reason to load Modernizr in the footer and you have checked
for all of the scenarios described in the link above, you can tell Modernizr to
load in the footer of the site.

```php
<?php
/**
 * Load Modernizr in the footer.
 */
function mytheme_r_modernizr_in_footer() {
	return true;
}
add_filter( 'r_modernizr_in_footer', 'mytheme_r_modernizr_in_footer' );
```
