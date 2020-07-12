# Overview
Flav-md should support `custom css` that enables us to add style designed by ourselves.

To achieve this feature, flav-md should offer some html class.

For example, when we write markdown shown bellow,
```md
# Title1
```
and want to make text color of h1(#) red,

flav-md creates html tags with class like below,

```md
<h1 class="flav-h1">Title1</h1> 
```

and all we have to do is write css like
```css
flav-h1 {
  color: red;
}
```