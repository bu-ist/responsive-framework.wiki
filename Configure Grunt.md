**Before you start, you should be familiar with:**

- [ ] [Our Sass structure](https://github.com/bu-ist/responsive-framework/wiki/Customizing-CSS-in-a-child-theme)
- [ ] [Our Javascript structure](https://github.com/bu-ist/responsive-framework/wiki/Customize-Javascript)
- [ ] [Our Grunt configuration](https://github.com/bu-ist/responsive-framework/wiki/Grunt-Configuration)

---

**In this article, we'll cover:**

- [Things to know before you begin](#keep-in-mind)
- [Starter examples](#three-examples-to-get-you-started)
	- [Speed up your compile process](#speed-up-your-compile-process)
	- [Write `admin.css` in SASS](#write-your-admincss-styles-in-sass)
	- [Include the same CSS in multiple stylesheets](#include-the-same-csssass-in-multiple-stylesheets)

---

By now, perhaps you've noticed that file - that `Gruntfile.js` file. If you're feeling punchy, or experimental, want to speed up your compile process a bit, or are wondering how YOU can share your very own Sass across multiple files, my friend: this is the place for you.

Your `Gruntfile.js` is an easy and powerful way to control how and when your files are processed each time you save. This file is a part of your theme and your changes will be committed to your repository, meaning you can safely structure your Sass or Javascript files in the way that makes sense for your project if you need to adjust something.

## Keep in mind:

- The changes you make to your Gruntfile are tied to your repository. Let's put that another way: **the changes you make to this file affect other people working on the project.**
- So now that you know that, you also know: **you can't rely on a Grunt plugin only you have installed.** Use the plugins included in Responsive, and propose a new one if you think you've found one that makes sense for all of us.
- In our environment, Grunt controls how your Sass and Javascript are processed and minified. These are sort of important things. Be sure you are getting what you expect out of Grunt before you commit your Gruntfile.

## Three examples to get you started

### Speed up your compile process

Let's start easy. You're working on a big theme with a lot of SASS. Compiling is starting to feel slow. You want a simple way to reduce that time by about half.

Did you know that Grunt automatically compiles both the unminified and minified versions of your Sass for you every time you save? You might be thinking - well, I only really need one of those right now - either the development Sass (unminified) or the production-ready Sass (minified), depending on how far along you are in your project. Speed things up by commenting out the one you don't need.

```js
sass: {
	/* Uncomment to run unminified CSS.
	devl: {
		options: {
			style: 'expanded',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.css': 'css-dev/style.scss',
			'ie.css': 'css-dev/ie.scss',
		}
	},
	*/
	prod: {
		options: {
			style: 'compressed',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.min.css': 'css-dev/style.scss',
			'ie.min.css': 'css-dev/ie.scss',
		}
	},
},
```

### Write your `admin.css` styles in SASS

Isn't it a drag that your shiny new `admin.css` file is... in CSS? Wouldn't you like it if you could just write those styles in Sass like everything else? Well, now you can. Just add it to `files` in both the `devl` and `prod` tasks in `sass` using this format:

`'your/output/path/yourStylesheet.css': 'your/input/path/yourSass.scss'`

Check out the example below.

```js
sass: {
	/* Uncomment to run unminified CSS.
	devl: {
		options: {
			style: 'expanded',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.css': 'css-dev/style.scss',
			'ie.css': 'css-dev/ie.scss',
			'admin/admin.css': 'css-dev/admin.scss',
		}
	},
	*/
	prod: {
		options: {
			style: 'compressed',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.min.css': 'css-dev/style.scss',
			'ie.min.css': 'css-dev/ie.scss',
			'admin/admin.css': 'css-dev/admin.scss',
		}
	},
},
```

### Include the same CSS/Sass in multiple stylesheets

GOT YOU. This is the same trick as above - you just need to structure your Sass in a way that it knows it needs to show up in two different places, and then tell it what files it needs to output to. Why would you want this?

- You're working on a multi-part article on Research and you need a separate stylesheet for each article. Most of the CSS is shared, but a tiny bit is different for each article. You don't want to have to put in the same CSS three times - what if something goes wrong?
- You're working with Shortcake and you always want your `custom-editor-style.css` and the shortcode styles on the main site to stay in sync.

Let's work with the Shortcake example. Here, you define that you need a new `custom-editor-style.css` file:

`'admin/custom-editor-style.css': 'css-dev/editor.scss'`

That gives you the stylesheet you need, but how do you keep your styles in sync? The answer: use a partial to separate out the basic shortcode styles you'll need in *both* the Wordpress editor and the main site. Then, include that as normal in both your `style.scss` and `editor.scss`.

Wondering about that Research article? Do the same thing, but triple it so you're working with three individual files.

Here's that Grunt example again:

```js
sass: {
	/* Uncomment to run unminified CSS.
	devl: {
		options: {
			style: 'expanded',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.css': 'css-dev/style.scss',
			'ie.css': 'css-dev/ie.scss',
			'admin/custom-editor-style.css': 'css-dev/editor.scss',
		}
	},
	*/
	prod: {
		options: {
			style: 'compressed',
			loadPath: 'bower_components/responsive-foundation/css-dev',
			bundleExec: true
		},
		files: {
			'style.min.css': 'css-dev/style.scss',
			'ie.min.css': 'css-dev/ie.scss',
			'admin/custom-editor-style.css': 'css-dev/editor.scss',
		}
	},
},
```

But this time, in your Sass, you'll have three files:

**_shortcodes.scss**
```sass
.button {
	background-color: $myColor;

	&:hover {
		background-color: lighten($myColor, 10%);
	}
}
```

**style.scss**
```sass
@import "shortcodes";
```

**editor.scss**
```sass
@import "shortcodes";
```

Simple as that!