This is a bun runtime project, hence won't work without bun. Install bun first following the instruction here https://bun.sh/

# Manual steps
Setting up the project from very scratch is a bit involved process, however not that complicated.
- Switch to the directory you want to start project in.
- Run the bun init command
```bash
bun init
```
- Follow the prompts.
- Create a public folder
  - Add favicon.ico file of your project here.
- Add the dependencies
```bash
bun add @fresh-bun/lib @fresh-bun/routing @fresh-bun/runtime
```
- Add dev dependencies
```bash
bun add -D @fresh-bun/cli tailwindcss @biomejs/biome
```
- Now, open the project in the code editor e.g. vscode, and add following scripts to the package.json file:
```json
{
...
 "scripts": {
    "dev": "fresh-bun dev .",
    "build": "NODE_ENV=production fresh-bun build .",
    "start": "bun run build && cd dist && NODE_ENV=production bun run index.js",
    "lint:check": "bunx @biomejs/biome check .",
    "lint": "bunx @biomejs/biome check --write .",
    "format:check": "bunx @biomejs/biome format .",
    "format": "bunx @biomejs/biome format --write ."
  },
...
}
```
- Modify the tsconfig.json
```json
{
 "compilerOptions": {
    ...
    "jsxImportSource": "preact",
    ...
  }
}
```
## Setup the folder structure
- Create "routes" folder
  - Add following files:
    - index.tsx
    - _layout.tsx
    - _error.tsx

- Create "styles" folder
  - Add "style.css" file

- Create "client" folder
  - Add "index.ts" file
  - Create "islands" folder
- Create file tailwind.config.ts
- Create file build.config.ts

## File contents.
Now that we have the skeleton of the project structure ready. Lets fill these files with contents.

### Starting from the index.ts file in the project root.
If you followed the instruction so far, bun automatically creates an index.ts file with the content `console.log("Hello via Bun!");`.
Let's replace the content with following
```ts
// index.ts
import { FreshBun } from "@fresh-bun/runtime";

const server = await FreshBun.create({ rootDir: import.meta.dir }).serve();
console.log(`Server started at ${server.url}`);
```

### The style.css file
Fresh-bun supports tailwind. Add following content to the file:
```css
/* ./styles/style.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```
### Routes folder
Now lets start modifying the files in the routes folder.

#### index.tsx

```ts
// ./routes/index.tsx
import { definePage } from "@fresh-bun/routing/pages";
import LayoutProvider from "@fresh-bun/routing/pages/layout-provider";

export default definePage(({ ctx }) => {
  return (
    <LayoutProvider ctx={ctx}>
      <h1 className={"text-3xl"}>Hello world</h1>
    </LayoutProvider>
  );
});
```
#### _layout.tsx
```ts
// ./routes/_layout.tsx
import {
  createScript,
  createStyle,
} from "@fresh-bun/routing/pages/client-helper";
import { defineLayout } from "@fresh-bun/routing/pages/layout-provider";

const Style = createStyle(import.meta.resolve("../styles/style.css"));
const Script = createScript(import.meta.resolve("../client/index"));

export default defineLayout(({ children, head }) => {
  return (
    <html lang="en">
      <head>
        <meta charSet="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        {head}
        <title>My Title</title>
        <Style />
        <Script />
      </head>
      <body>{children}</body>
    </html>
  );
});


```

#### _error.tsx
```ts
// ./routes/_error.tsx
import { definePage } from "@fresh-bun/routing/pages";
import LayoutProvider from "@fresh-bun/routing/pages/layout-provider";

export default definePage(({ ctx }) => {
  return (
    <LayoutProvider ctx={ctx}>
      <h1 className={"text-error text-3xl"}>Error on this page</h1>
    </LayoutProvider>
  );
});
```

Now we are almost ready. Final two steps.
- In the tailwind.config.ts file at the project root.
```ts
// tailwind.config.ts
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./routes/**/*.{ts,tsx}",
    "./client/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
  ],
  theme: {
    extend: {},
  },
  safelist: [],
  plugins: [],
};
```
Final piece to bring it all together, add the following content to build.config.ts
```ts
// build.config.ts
import tailwindConfig from "./tailwind.config";

const build = {
  rootDir: import.meta.dir,
  serverEntryPoint: "index.ts",
  build: {
    distFolder: "./dist",
    minify: false,
    tailwindConfig,
  },
};
export default build;
```
Now we have successfully setup the project. It is time to test things out!

```bash
bun run dev
```
Should have output something looking like this:

<img width="297" alt="image" src="https://github.com/user-attachments/assets/19dd1663-c84d-406b-adcf-1f531b007b1c">

Open your browser and enter http://localhost:3000

<img width="424" alt="image" src="https://github.com/user-attachments/assets/ac6c096b-f68c-4354-bc12-4058c1bab321">

## Building for production

Although Bun can run typescript we do require bundling for production use case. This is mainly to avoid having to have node_modules folder in the production, hence making the size of deployed app small.

```bash
bun run build
```
Note that the command is `bun run build`, NOT the bun's built-in `bun build`

Now the `dist` folder is created.
```bash
cd dist
bun run index.js
```
Open the browser and go to localhost:3000. You should see same output.

To deploy the app to production, copy the dist folder and start index.js file as the server entry-point.

