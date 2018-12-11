# Banners
Preview each design on this page: [https://jsfiddle.net/Jack_Buehner/n86e2o45/7/](https://jsfiddle.net/Jack_Buehner/n86e2o45/7/)

Note: Standard banners default to using a blue background.

## Standard banners
### Standard banner
```html
<div class="banner">
  <div class="container">
    <h3 class="size8">standard banner</h3>
  </div>
</div>
```
### Standard banner with button
```html
<div class="banner">
  <div class="container">
    <h3 class="size8">standard banner with button</h3>
    <div class="buttonrow">
      <a href="---page---.html" type="button" variant="light">normal button</a>
    </div>
  </div>
</div>
```
### Standard banner with text
```html
<div class="banner">
  <div class="container">
    <h3 class="size8">standard banner with text</h3>
    <p>As much text as you want can be put here.</p>
  </div>
</div>
```
### Standard banner with button and text
Note: Buttons should always go last
```html
<div class="banner">
  <div class="container">
    <h3 class="size8">standard banner with button and text</h3>
    <p>As much text as you want can be put here.</p>
    <div class="buttonrow">
      <a href="---page---.html" type="button" variant="light">normal button</a>
    </div>
  </div>
</div>
```
## Banners with page title
Use these at the top of the page. When the page shrinks to a smaller size and switches to the mobile view (this is automatic), the page disappears from the banner, and instead, it appears in the titlebar. The titlebar will use the text from the `<title>` tag in the `<head>` if the page, so be sure to give an appropriate title in that space.

This effect can be applied to any element or any other banner by applying the `hide-mobile` class to the appropriate element.

### Standard banner (title)
```html
<div class="banner hide-mobile">
  <div class="container">
    <h3 class="size8">standard banner that hides on smaller screens</h3>
  </div>
</div>
```
### Standard banner with text (title)
```html
<div class="banner">
  <div class="container">
    <h3 class="size8 hide-mobile">standard banner with text</h3>
    <p>As much text as you want can be put here.</p>
  </div>
</div>
```
### Standard banner with button and text (title)
Note: Buttons should always go last
```html
<div class="banner">
  <div class="container">
    <h3 class="size8 hide-mobile">standard banner with button and text</h3>
    <p>As much text as you want can be put here.</p>
    <div class="buttonrow">
      <a href="---page---.html" type="button" variant="light">normal button</a>
    </div>
  </div>
</div>
```
## Banners with extra vertical padding
Extra padding can be applied to any banner by adding the `extra-padding-y` class to the `div` with the `container` class.
[Learn more about padding](https://www.w3schools.com/css/css_padding.asp)
### Standard banner with extra vertical padding
```html
<div class="banner extra-padding-y">
  <div class="container">
    <h3 class="size8>banner with extra vertical padding</h3>
  </div>
</div>
```
### Standard banner with text with extra vertical padding
```html
<div class="banner extra-padding-y">
  <div class="container">
    <h3 class="size8>banner with extra vertical padding</h3>
    <p>This is banner text</p>
  </div>
</div>
```
## Centered banners
Centered banners have centered text, but never have buttons. Additionally, they are only present at the top of the page, and they have extra [padding](https://www.w3schools.com/css/css_padding.asp).
### Standard banner with centered title
```html
<div class="banner extra-padding-y center hide-mobile">
  <div class="container">
    <h3 class="size8>centered banner</h3>
  </div>
</div>
```
### Standard banner with centered title and centered text
```html
<div class="banner extra-padding-y center hide-mobile">
  <div class="container">
    <h3 class="size8>centered banner</h3>
    <p>This banner text is centered</p>
  </div>
</div>
```
## Additional banner colors
### Red
Add the class `red` to the same `div` with the `banner` class.
```html
<div class="banner red">
  <div class="container">
    <h3 class="size8>red banner</h3>
  </div>
</div>
```
### White
Add the class `white` to the same `div` with the `banner` class.
```html
<div class="banner white">
  <div class="container">
    <h3 class="size8>white banner</h3>
  </div>
</div>
```
### Blue (default)
Add the class `blue` to the same `div` with the `banner` class. The color class can also be removed, and the banner with default to blue.
```html
<div class="banner blue">
  <div class="container">
    <h3 class="size8>blue banner</h3>
  </div>
</div>
```