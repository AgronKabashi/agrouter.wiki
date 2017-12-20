There are times when you want to wait for the result of an asynchronous operation to complete before returning anything from an action. 
By returning a promise you are telling agrouter to wait until it has resolved before proceeding with traversing the route tree.

```js
import { ROUTE_ACTION } from "agrouter";

const routes = {
  "/": {
    [ROUTE_ACTION]: () => new Promise(resolve => {
      setTimeout(() => resolve("Resolved after 1s", 1000));
    }),
    "articles": () => import("./modules/articles.js").then(() => "Done")
  }
};

const router = createRouter(routes, ...);

// Navigating to "/articles" would result in waiting 1 second then
// dynamically loading the articles module before finally outputting "Done"
router.navigate("/articles").then(results => {
  ...
});
```