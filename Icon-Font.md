A complete list of all available icons with categories and tags can be found on the CDN at:

<http://www.bu.edu/cdn/fonts/icons/bu-default-icons/specimen-icons.html>

You can also view the Sass file at:

<https://github.com/bu-ist/responsive-foundation/blob/master/css-dev/burf-theme/_icons.scss>


***

1) In CSS:

**Preferred method:** if using `burf-theme`, `@extend` the icon class you want to use.

```sass
.your-custom-class {
	@extend %icon-action;
}
```

Alternately, you can hand-code the same thing:

```sass
.your-custom-class:before {
    font-family: "bu-default-icons";
    content: "\EE00";
}
```

2) Directly in markup:

```css
.your-custom-class {
	font-family: "bu-default-icons";
}
```
```html
<p>Look at this cool action icon <i class="your-custom-class">&#60928;</i> we can use!</p>
```

