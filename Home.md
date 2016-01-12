## How to use Simple Icons

Here are some possible ways to implement Simple Icons on your site.

-  Copy SVG code into your HTML

   ```html
   <a href="https://twitter.com/bathtype">
     <svg>…</svg>
   </a>
   ```
- Use an `<img>` element

  ```html
  <a href="https://twitter.com/bathtype">
    <img src="twitter.svg" alt="@bathtype on Twitter">
  </a>
  ```
- Use a background image

  ```html
  <a href="https://twitter.com/bathtype" class="icon--twitter">@bathtype on Twitter</a>
  ```

  ```sass
  .icon--twitter {
    background-color: #55ACEE;
    background-image: url(twitter.svg);
    background-position: center;
    background-repeat: no-repeat;
    background-size: 1em 1em;
    display: inline-block;
    line-height: 1em;
    overflow: hidden;
    padding: 0.5rem;
    text-indent: 100%;
    vertical-align: top;
    white-space: nowrap;
    width: 1em;
  }
  ```

[See these on JSFiddle](https://jsfiddle.net/danleech/3n1bqhmd/)