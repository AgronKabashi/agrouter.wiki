Create a router by calling `createRouter` and passing in a [route configuration](https://github.com/AgronKabashi/agrouter/wiki/Configuring-Routes).

```js
import createRouter from "agrouter";
import routes from "./routes";

const options = {
  history: .../* Your history api */
}

const router = createRouter(routes, options);
```

Navigate to uri
```js
router.navigate("/articles/5")
  .then(results => ...);
```
