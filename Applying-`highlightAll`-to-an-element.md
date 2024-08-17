For scoping and a potential performance improvement, here's a function to apply `highlightAll` to a single element:
```javascript
const highlightAllElement = el => el.querySelectorAll('pre code').forEach(hljs.highlightElement)
```