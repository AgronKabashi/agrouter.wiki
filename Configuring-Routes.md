To define your routes you need to create an object where each property name represents an uri segment. The value can be a function (leaf node) or an object (group node) with an `action` function that is called when that segment is traversed. The idea is to perform some operation and/or return some data that is relevant for that specific uri segment.

### Leaf node action
```js
export default {
  "/": () => {/* Do something */}
};
```

### Group node action
```js
import { ROUTE_ACTION } from "agrouter";
export default {
  "/": {
    [ROUTE_ACTION]: () => {/* Do something for / route */}
  }
};
```

### Actions
All actions to a specific route will be executed. This gives you a more granular control of what to do for each part of an url if needed.

```js
// Navigating to /user will execute both
// the root and the user action
export default {
  "/": {
    [ROUTE_ACTION]: () => {/* Do something for / route */},
    "user": () => {/* Do something for /user route */},
    "settings": () => {/* Do something for /settings route */}
  }
};
```

