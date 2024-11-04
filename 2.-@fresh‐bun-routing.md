The fresh-bun/routing library provides middlewares for filesystem routing, JSX rendering, static routing etc.

```ts
import { AppServer } from "@fresh-bun/lib";
import { fileSystemRouter } from "@fresh-bun/routing/filesystem-router";
import { errorPage, pageHandler } from "@fresh-bun/routing/pages";

const app = new AppServer(import.meta.dir);
using server = app.use(errorPage())
                  .use(serveStatic("./static"))
                  .use(fileSystemRouter("./routes", pageHandler()))
                  .listen();
```
It also provides helper functions to work with layouts, styles, client-js, pages etc.

This library sits between the @fresh-bun/lib, and @fresh-bun/runtime.