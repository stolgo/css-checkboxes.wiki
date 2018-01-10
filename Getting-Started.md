# CSS Checkboxes
Customizable CSS checkboxes

## Getting Started
1. Add the stylesheet to your code - there are 2 ways to do this:
	* From <https://stolgo.github.io>, add the following line to the `<head>` of your code:
		```
		<link rel="stylesheet" type="text/css" href="https://stolgo.github.io/css-checkboxes/css-checkboxes.css">
		```
	* [Download *css-checkboxes.css* from github.com/stolgo/css-checkboxes](https://github.com/stolgo/css-checkboxes/releases).
---

2. To add a checkbox, add the following to your code:
```
<label class=“checkbox-container”>
	<input type=“checkbox”>
	<span class=“checkbox shape-size color”></span>
</label>
```
Change the following:
* **Label class**: use class `“checkbox-container”` when the checkbox size is *24*, and class `“checkbox-container-small”` when the checkbox size is *16*.
* **Shape**: the shape of the checkbox, e.g. square or circle.
* **Size**: the size of the checkbox in pixels, e.g. 16 or 24.
* **Color**: the color of the checkbox, e.g. red, blue or black. Visit <https://stolgo.github.io/css-checkboxes> to see all the colors that you can use.

For example, this code adds a blue square checkbox that is 24 pixels high and wide:
```
<label class=“checkbox-container”>
	<input type=“checkbox”>
	<span class=“checkbox square-24 blue”></span>
</label>
```

**NOTE: You can _also_ use `<i>` instead of `<span>`.**

---

3. To add text next to your checkbox, write the text after the `<label>` start tag.
For example:
```
<label class=“checkbox-container”>Example text
	<input type=“checkbox”>
	<span class=“checkbox shape-size color”></span>
</label>
```
If you don't want to add text, write `&zwnj` after the `<label>` start tag.
