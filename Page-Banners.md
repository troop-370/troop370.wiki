# **THIS CONTENT IS DEPRECIATED**

## Initial Summary
Page banners are the banners at the top of most pages. They can contain headings, subtitles, paragraphs, and buttons.


## Implementing
The base structure for a page banner with no content is as follows:
```
<banner>
  <container>
    <!-- content goes here -->
  </container>
</banner>
```

### Headings
Only `h3-8` headings may be added in page banners. For other headings, use `content-strip`.
```
<banner>
  <container>
    <h3-8>Banner</h3-8>
  </container>
</banner>
```

### Subtitle
Add the `subtitle` element. Subtitles should be short.
```
<banner>
  <container>
    <h3-8>Banner</h3-8>
    <subtitle>subtitle</subtitle>
  </container>
</banner>
```

### Paragraph
For sentences of longer descriptions within a page banner, use a `p` element.
```
<banner>
  <container>
    <h3-8>Banner</h3-8>
    <p>This is a paragraph element.</p>
  </container>
</banner>
```

### Buttons
To add buttons, add a `buttonrow` parent element with `a` child elements that have the attribute and value `type="button"`. Remember add the attribute and value `variant="dark"` for buttons on light backgrounds and the attribute and value `variant="light"` for buttons on dark backgrounds to ensure button visibility. It is best to limit the amount of buttons to only one within page banners.
```
<banner>
  <container>
    <h3-8>Banner</h3-8>
    <p>This is a paragraph element.</p>
    <buttonrow>
      <a href="#" type="button" varient="dark">Button</a>
    </buttonrow>
  </container>
</banner>
```

## See it in action
View in jsfiddle: https://jsfiddle.net/Jack_Buehner/7L3ekspj/10/?utm_source=website&utm_medium=embed&utm_campaign=7L3ekspj

<iframe width="100%" height="300" src="//jsfiddle.net/Jack_Buehner/7L3ekspj/8/embedded/html,result/dark/" allowfullscreen="allowfullscreen" allowpaymentrequest frameborder="0"></iframe>