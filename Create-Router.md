Create a router by calling `createRouter` and passing in the route configuration object.

```js
import createRouter from "agrouter";
import routes from "./routes";

const router = createRouter(routes);
```

Navigate to uri
```js
router.navigate("/articles/5");
```
