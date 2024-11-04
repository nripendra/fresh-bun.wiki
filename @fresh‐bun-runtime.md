The runtime wires up the @fresh-bun/lib and @fresh-bun/routing to some opinionated defaults and provides a way to plugin the application startup process for the dev environment.

## The defaults are:
- Static route (./public)
  The content in public folder are statically routed at the root url (i.e. "public" is not part of the url.). For example favicon.ico is placed in this folder. 

- Routes folder (./routes)
  The file system router will resolve all the request to one of the ts(x) file in routes folder.

- Error page (./routes/_error.tsx)
  All the error gets rendered into the error page and the template is provided through `_error.tsx`.

- layout (./routes/_layout.tsx)
  The layout is wrapper html portions that is common to all the pages. fresh-bun has concept of layout providers and nested layouts. The _layout.tsx serves as the default layout when a layout provider is used.

## Plugins
As mentioned earlier the runtime also provided two methods `beforeServerStart` and `afterServerStart` that is used by the development environment.

With the run time your code to setup app is simplified:
```ts
const { FreshBun } = await import("@fresh-bun/runtime");
using server = await FreshBun.create({ rootDir: import.meta.dir }).serve();
```
This starts a server that is pre wired to serve static content from public folder, filesystem router pointed to ./routes folder, error page pointed to ./routes/_error.tsx etc.

