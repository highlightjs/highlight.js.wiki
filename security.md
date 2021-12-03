# "One of your code blocks includes unescaped HTML" (XSS attack vector)

This is the landing page Highlight.js links to when it detects a potential XSS attack vector. In your web console you'll see:

<blockquote>

One of your code blocks includes unescaped HTML. This is a potentially serious security risk.

https://github.com/highlightjs/highlight.js/wiki/security

[&lt;HTML element in question&gt;]

</blockquote>

### Unescaped HTML

This warning indicates that a code block on your page contains unescaped HTML:

```html
<pre><code class="language-html">
  <h1>This is a header</h1>
</code></pre>
```

See the `h1` tags above.  **This is not correct.**  

Actual HTML code (that you're trying to highlight) inside code blocks should be properly escaped:

```html
<pre><code class="lang-html">
  &lt;h1&gt;This is a header&lt;/h1&gt;
</code></pre>
```

Here the `<` and `>` have been replaced with their HTML safe equivalents.


Reference: 

- https://github.com/highlightjs/highlight.js/issues/2886
- https://www.acunetix.com/blog/articles/preventing-xss-attacks/

## FAQ

### Why is this Bad?

Unescaped HTML can lead to security vulnerabilities in the form of XSS attacks.  Actual (intentional) HTML inside of `code` blocks (which is valid in the HTML spec) is simply not something out library supports because far too often people just shoot themselves in the foot with it.


### Can I just disable the warning?

Yes, our [documentation](https://highlightjs.readthedocs.io/en/latest/api.html#configure) explains how - but this is not something most users should need.  

### What if I really, really want to mix real HTML with my highlighted code?

_We won't support this in Core._  This type of support could easily be added via a plugin.  If someone is willing to bring the [old HTML merge plugin](https://github.com/highlightjs/highlight.js/issues/2889) up-to-date and maintain and support it, they are free to do so.


