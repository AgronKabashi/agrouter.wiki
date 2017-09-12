It's possible to cover dynamic routes by using regular expressions as keys. You can also define them as strings but then you need to make sure that they're escaped properly and your IDE won't be able to validate them properly.

You can use any valid regex expression.
```js
export default {
  "/": {
    routes: {
      "/(\\d+)/": ([wholeInput, id]) => `Extracted ${id} from ${wholeInput}`,
      [/(\w+)=([^&]*)/g]: (groups) => `Extracting query strings: ${groups}`
    }
  }
}
```

The first argument to a regex action method will always be a regex match result. [See here for more info about match.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec)