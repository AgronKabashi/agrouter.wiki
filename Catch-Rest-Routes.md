In certain cases, like with search queries, you might want to handle the uri segments yourself. For these moments you can use a catch rest route for all sub routes.

```js
export default {
  "/": {
    routes: {
      "search": {
        routes: {
          "*": searchParameters => {
            // Do something with these search parameters
          }
        }
      }
    }
  }
};
```

With the configuration above, when the visitor navigates to any url under `/search` agrouter would stop traversing the tree any deeper after reaching the `*` route, aka catch rest. The catch rest route's action would be invoked with the remaining uri segments as an array argument.

For instance, navigating to `/search/products/iphone` would invoke the catch rest route action with the arguments `["product", "iphone"]`