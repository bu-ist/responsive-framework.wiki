**Before you start, you'll need:**

- [ ] A shiny new [child theme](Starting-a-New-Project)
- [ ] A browser with [source map support](http://thesassway.com/intermediate/using-source-maps-with-sass#enabling-source-maps-in-the-browser)

---

**In this document, we'll cover:**

- [Sass in the Responsive Framework](#sass-in-the-responsive-framework)
  - [`burf-base`](#burf-base)
  - [`burf-theme`](#burf-theme)
- [Setting up your style.scss file](#setting-up-your-stylescss-file)
  - [Import the styles you need](#import-the-styles-you-need)
- [How overriding works with Sass and variables](#how-overriding-works-with-sass-and-variables)
  - [Overriding SASS](#overriding-sass)
  - [Overriding variables](#overriding-variables)
- [Adding partials to override Sass and variables](#adding-partials-to-override-sass-and-variables)
  - [Add a partial to override variables](#add-a-partial-to-override-variables)
  - [Add a partial to override CSS](#add-a-partial-to-override-css)
  - [Find out what variables you need to override](#find-out-what-variables-you-need-to-override)

---

<br>
# Sass in the Responsive Framework

Your new child theme comes with a number of styles built-in to help jumpstart theme development. In your `bower_components` folder, you'll see a `css-dev` folder which contains all the nitty gritty stuff we thought might be helpful for you. The styles that matter to you break down neatly into two parts: `burf-base`, and `burf-theme`.

> **"Burf"? Really?** Yeah, we know. It stands for BU Responsive Framework. It's more palatable than it sounds.

#### `burf-base`

The *base* styles take care of the most basic styles you will need in your new theme. The sorts of things you'll find in here are browser styling resets, styling for HTML elements, grid and layout stuff, and basic typography styles. If you're looking at styles on **a basic HTML tag - think stuff not specific to BU** - it's probably styled in here.

Even highly customized themes often benefit from including the base styles. These help keep things consistent and predictable across browsers.

#### `burf-theme`

The *theme* styles are responsible for Responsive looking like ... well, Responsive. This set of files is where you'll find all the styles that are specific to our framework, or specific to BU. BU-built plugins, such as `BU Navigation` and `BU Profiles`, are all styled in here. You'll also find basic template styles, layout styles, and icons in here. If you're looking at styles on **a CSS class or ID, or something Wordpress- or BU-specific**, the styles are probably in here.

The styles are still very bare bones, so the vast majority of themes will benefit from including the theme styles as well. These help keep a consistent look and feel across BU sites using the Repsonsive framework.

<br>
# Setting up your style.scss file

If you took a look at the `burf-base` and `burf-theme` folders, you may have noticed a number of individual Sass files with underscores in front - [partials](http://sass-lang.com/guide#topic-4) - and a file full of [imports](http://sass-lang.com/guide#topic-5). **Partials include the SASS/CSS rules and variables** that compile to your final CSS. **Imports determine which files get pulled in and in what order** they will be dealt with. To reiterate:

- **Partials** are sets of *related* SASS, CSS, and variables
- **Imports** tell the compiler to get partials, and in what order to look at them in

> **Should I create my own partials?** Yes! We'll create a few in a minute. There are no hard and fast rules on how to name and structure your partials, because every project is different. If you have a large project, you might want to split things up more than just a `_project_custom.scss` partial. Just set things up in a way that will be clear and easy for others to maintain.

#### Import the styles you need

By default, your `style.scss` file imports both `burf-base` and `burf-theme` as a whole.

```
// Import base foundation styles
@import "burf-base";

// Import additional theme styles. Optional.
@import "burf-theme";
```

**This is fine for most projects.** However, if you're building a very custom theme and find yourself fighting the framework, you don't have to use these styles. In fact, you don't even have to use `burf-base` or `burf-theme` as a group. You can pick and choose individual files out of each of these groups, so you're only importing exactly what you need. A theme that only needs the grid framework may import just the grid partial by specifying the folder path it lives in, like so:

```
// Import ONLY base grid styles
@import 'node_modules/responsive-foundation/css-dev/burf-base/grid';
```

For this documentation, we assume you're using everything. However, know that you can pick and choose files if you need to. All the same principles will still apply.

<br>
# How overriding works with Sass and variables

To customize the styles and override variables in a theme, you will need to add your own partials and import them in the `style.scss` file. But first, you should know a few things about how Sass handles the code you're writing.

#### Overriding SASS

Just like CSS, when you write the same rule twice, the last set of properties will "win" and override the old rules. In this example:

```css

// in a partial imported at the top of your style.scss...
.brand {
  color: blue;
}

// in a partial imported at the bottom of your style.scss...
.brand {
  color: red;
}
```

The brand color would compile to be red. Simple and straightforward. Your override can be in the same file, or in a completely different partial - it doesn't matter. In general, the last rule declared wins.

> **Overriding `@extend` with another `@extend`** The only exception is [@extend](http://sass-lang.com/guide#topic-7). This is a very useful feature of Sass which lets you share CSS properties between selectors, and it works by grabbing your class and adding it wherever your original `@extend` was. So this:

> ```scss
.bigger {
  text-transform: uppercase;
  font-size: 100px;
}

> (many lines later)

> .my-class {
  @extend bigger;
  font-size: 10px;
}
```

> compiles to:

> ```css
.bigger,
.my-class {
  text-transform: uppercase;
  font-size: 100px;
}

> (many lines later)

> .my-class {
  font-size: 10px;
}
```
> You can and should use `@extend` to write CSS that you repeat over and over, but always keep in mind that **your `@extend` will compile wherever the rule you're extending from lives.** That can make overriding `@extend` with another `@extend` very tricky. Think carefully about the order of the classes you want to extend if you want to set your CSS up this way.

> This [Stack Overflow answer](http://stackoverflow.com/questions/19553546/scss-override-an-extend-with-another-extend) has a very good explanation of what happens and how to avoid it.

#### Overriding variables

Unlike CSS and Sass, to override a variable, you must declare it **before - not after - the variable in the framework**. It's like CSS opposite day. Things that come first win.

> **WHAT? Why?** Well, we have two problems. We want to tell the compiler to use the variables so we can quickly change things like colors themewide, and the compiler wants to know what's in the variables. But we don't know what YOU want in the variables. That's your job! Hence: a standoff. Sass won't compile until it knows what the variables stand for, and the framework doesn't know what variables you need to use until you tell it what you want to change.

> Problem two: Sass reads and compiles from the top down. So let's say you tell Sass that you want your `$color-brand` variable to be blue. Everywhere that `$color-brand` is used, Sass says "you are blue" and moves on.

> Imagine you were doing this and someone tells you at the very end of all your files "oh no jk lol `$color-brand` is actually hot pink". Are you going to go back through and change all those variables and redo all that work you just did? No! You politely tell them you needed to know that at the beginning and ignore it. So does SASS. Hence, why if you try to override a variable that already exists, it's ignored.

> The way we get around this is by using a `!default` marker on the variables in the framework. This says to Sass "Hey, if this variable doesn't already exist, use this value wherever the variable is used in the CSS." It gives Sass something to put in if you don't tell it exactly what to do with every single variable in the framework. So if you need to change a variable, tell Sass at the beginning - before it hits those default variables - so it knows what to do when it comes across that variable in the SCSS files.

<br>
# Adding partials to override Sass and variables

Now that you know how Sass thinks, it's (finally!) time to add your own partials and do some overriding.

#### Add a partial to override variables

Let's start with variables. Remember the key things Sass needs from you:

- What it should replace your variable with
- *Before* the `!default` variable is declared

For this tutorial, make two new files in your `css-dev` folder:

- `_your-project-name-base.scss`, and
- `_your-project-name-theme.scss`

Include them in your `style.scss` file like so:

```scss
// your-project-name variables to override base
@import "your-project-name-base";

// Import base foundation styles
@import "burf-base";

// your-project-name variables to override theme
@import "your-project-name-theme";

// Import additional theme styles. Optional.
@import "burf-theme";
```

Use `_yourProjectName-base.scss` to override variables that are defined in `burf-base`, and `_yourProjectName-theme.scss` to override variables that are defined in `burf-theme`.

> **Why do we need two files?** Remember that you can't use a variable that hasn't been declared yet, because Sass won't know what you want in it. As an example, you can't use the Responsive black color variable, `$color-grayscale-0`, in any file that you import before `burf-base`. Being aware of this will help you choose how to set up your variables files. If you need access to a certain set of variables - say, the color variables in `burf-base` - and you want to use some of those variables in `burf-theme`, like so:

> ```
> $color-body-bg:                            $color-grayScale-f;
> ````

> You need to be able to put that rule *above* `burf-theme`, but *below* `burf-base`. But you'll probably want to override some stuff in `burf-base` too, so you need a separate file that lives above `burf-base` to do that. As a bonus, it will be clear from your file names what you are overriding.

#### Add a partial to override CSS

Unlike variables, CSS is sane and anything at the bottom will override just fine, just like you would expect it to. You should include custom CSS files at the bottom.

Create a new file in your `css-dev` folder called `_yourProjectName-custom.scss`. This is where you will put any custom CSS rules you write in.

Include it in your `style.scss` file after all other files, like so:

```scss
// your-project-name variables to override base
@import "your-project-name-base";

// Import base foundation styles
@import "burf-base";

// your-project-name variables to override theme
@import "your-project-name-theme";

// Import additional theme styles. Optional.
@import "burf-theme";

// your-project-name custom styles
@import "your-project-name-custom";
```

#### Find out what variables you need to override

Use the inspector as normal to find out where the CSS you need to override is. If you have [source maps enabled](http://thesassway.com/intermediate/using-source-maps-with-sass#enabling-source-maps-in-the-browser), you should see a partial and a line number instead of the CSS file name, like so:

[[https://github.com/bu-ist/responsive-framework/wiki/assets/ff-sourcemaps.png]]

Find that file and that line number. If a variable exists for what you want to change, you'll find it there.

With that, you're ready to start customizing your theme. Start by customizing variables. When you hit a wall, or there aren't any variables that help you with what you need, then write custom styles to fill that gap. And whatever you do - make sure you follow the [CSS and Sass coding standards](https://github.com/bu-ist/coding-standards/blob/master/css-and-sass/README.md). Happy theming!

#### What's next?

Check out the [Responsive Foundation Documentation](https://bu-ist.github.io/responsive-foundation/sassdoc/) to see all the Sass helpers and variables available to you in our framework.