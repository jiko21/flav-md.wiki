# Overview
Flav-md should support `custom css` that enables us to add style designed by ourselves.

To achieve this feature, flav-md should offer some html class.

For example, when we write markdown shown bellow,
```md
# Title1
```
and want to make text color of h1(#) red,

flav-md creates html tags with class like below,

```html
<h1 class="flav-h1">Title1</h1> 
```

and all we have to do is write css like.
```css
.flav-h1 {
  color: red;
}
```

We strongly recommend to use html class instead of html tag name because using html tag in flav-md css affects outer page (html) that uses flav-md as a library to rendering markdown.

# CSS Class For Flav-md
## Common rule
* Each class should have prefix `flav-md-`.
## Class for Each Tag
### flav-md-h(1-6)
class for h(1-6) tags.
### flav-md-img
class for image tag
### flav-md-a
class for anchor tag
### flav-md-p
class for p tag

## common-tag
Also, flav-md provides common tag for texts
### flav-md-h
class for h(1-6) tag
### flav-md-text
class for text(h1-6, p) tag