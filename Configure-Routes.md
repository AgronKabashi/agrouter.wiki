To define your routes you need to create an object where each property name represents an uri segment. The value can be a pure function (leaf node) or an object (group node) with an `action` function that is called when that segment is traversed. The idea is to perform some operation and/or return some data that is relevant for that specific uri segment.

```js
// Most basic configuration with a single route
export default {
  "/": () => "Root"
};
```

```js
// All actions to a specific route will be triggered.
// If you for instance navigate to /about then
// both the root action and the about action will be executed
export default {
  "/": {
    action: () => "Root",
    routes: {
      "about": () => "About"
    }
  }
};
```

```js
// Use pure functions for leaf nodes and objects
// for group nodes
export default {
  "/": {
    // Note that there is no action method here. It is optional for group nodes
    routes: {
      "leaf": () => "Leaf node",
      "group": {
        action: () => "Group node",
        routes: { /* More routes */ }
      }
    }
  }
};
```

```js
// It's also possible to cover dynamic routes using regular expressions as keys.
// These expressions must start and end with a "/"
export default {
  "/": {
    routes: {
      // The argument list will be an Array containing the entire match
      // result and any parentheses-captured matched results
      [/\d+/]: ([id]) => `Got id ${id}`,
      // It's possible to use regex flags such as global
      [/(\w+)=([^&]*)/g]: (groups) => `Extracting query strings: ${groups}`
    }
  }
}
```
