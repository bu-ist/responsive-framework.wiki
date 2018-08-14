A complete list of all available icons with categories and tags can be found on the CDN at:

<http://www.bu.edu/cdn/fonts/icons/bu-default-icons/specimen-icons.html>

You can also view the SASS file at:

<https://github.com/bu-ist/responsive-foundation/blob/master/css-dev/burf-theme/_icons.scss>


***

1) In CSS:

**Preferred method:** if using `burf-theme`, `@extend` the icon class you want to use.

```sass
.yourCustomClass {
	@extend %icon-action;
}
```

Alternately, you can hand-code the same thing:

```sass
.yourCustomClass:before {
    font-family: "bu-default-icons";
    content: "\EE00";
}
```

2) Directly in markup:

```css
.yourCustomClass {
	font-family: "bu-default-icons";
}
```
```html
<p>Look at this cool action icon <i class="yourCustomClass">&#60928;</i> we can use!</p>
```

