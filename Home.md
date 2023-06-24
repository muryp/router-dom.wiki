# @muryp/router-dom docs
Welcome to the router-dom wiki!
## Introducing @muryp/router-dom - Router and SPA Library for Astro JS
@muryp/router-dom is a powerful and lightweight routing library specifically designed for Astro JS. It provides seamless integration with Astro JS projects and offers a simple and efficient way to build Single Page Applications (SPAs) without the need for additional frameworks.

### Key Features

- **Router and SPA Support:** @muryp/router-dom enables developers to create robust SPAs and manage client-side routing in Astro JS projects. It provides a smooth navigation experience and allows for dynamic content loading without page refreshes.

- **Astro JS Compatibility:** The library is fully compatible with Astro JS, a modern static site builder for faster websites. By using @muryp/router-dom with Astro JS, you can enjoy the benefits of a static site generator and a powerful routing system together.

- **TypeScript Support:** @muryp/router-dom is built with TypeScript, providing strong typing support for a more reliable and maintainable development experience. TypeScript enables better code quality, editor autocompletion, and catching potential errors during the development process.

### Requirements

To use @muryp/router-dom, make sure you meet the following requirements:

- Astro JS: Ensure you have Astro JS installed in your project. It provides the foundation for building static websites with dynamic capabilities.

- Node.js v16 LTS: The library requires Node.js version 16 (or later) to ensure compatibility and take advantage of the latest JavaScript features.

- TypeScript: It is recommended to use TypeScript for your Astro JS project to leverage the full benefits of **@muryp/router-dom** typing support.

### Installation

You can install @muryp/router-dom using one of the following package managers: npm, Yarn, or pnpm.

**NPM:**
```bash
npm install @muryp/router-dom
```

**Yarn:**
```bash
yarn add @muryp/router-dom
```

**PNPM:**
```bash
pnpm add @muryp/router-dom
```
## Configuration
```typescript
import type { RouterRule } from '../../src'

const id: number[] = []
for (let i = 0; i < 15; i++) {
  id.push(i)
}

const BASE_URL = import.meta.env.MODE === 'development' ? '' : '/muryp'
export const ROUTER_RULE: RouterRule = {
  NOT_FOUND: { html: '404 not found', title: 'page 404', url: '404' },
  BASE_URL,
  LIST_RULE_ROUTES: [
    {
      url: '/',
      callback: async function() {
        return { html: 'page home', title: 'page home' }
      },
    },
    {
      url: '/about',
      callback: async function() {
        return { html: 'page about', title: 'page about' }
      },
      domTarget: () => {
        return document.getElementById('root')
      },
    },
    {
      url: '/about/{id}',
      callback: async function(arg: any) {
        const id = arg?.id
        return { html: `page about id: ${id}`, title: `page about by id - ${id}` }
      },
      listLink: { id },
    },
    {
      url: '/about/{id}/details',
      callback: async function(arg: any) {
        const id = arg?.id
        return { html: `page about id: ${id}, details sekali`, title: 'page about by id sekali' }
      },
      listLink: { id },
    },
    {
      url: '/about/{id}/{sub}',
      callback: async function(arg: any) {
        const id = arg?.id
        const sub = arg?.sub
        const title = `pages with ${id} on sub : ${sub}`
        const html = `
<h1>pages with ${id} on sub : ${sub}</h1>
<p>content paragraf with ${id} on sub : ${sub}</p> 
`
        return { html, title }
      },
      listLink: async function() {
        // this function will be executed once in pages
        const sub = ['private', 'public']
        return { id, sub }
      },
    },
  ],
}
```

### Configuration Details

#### NOT_FOUND
- `html`: The HTML content to be rendered for pages not found.
- `title`: The title of the 404 page.
- `url`: The URL for the 404 page.

#### BASE_URL
- `BASE_URL`: This variable holds the base URL of your web application. If your web application is located in a subdomain, use this variable to specify the subdomain path. For example, if your subdomain is `/subdomain`, set `BASE_URL` to `'/subdomain'`.

#### LIST_RULE_ROUTES
- `LIST_RULE_ROUTES`: This array contains a list of route rules for your web application.

##### Route Rule Properties
- `url`: The URL pattern for the route. Use `{args}` to define dynamic segments in the URL. example `/about/{id}` the id can be random and can get in args callback.
- `callback`: A function that will be executed when the URL matches the route. this will have args if url contain `{args}`. It should return an object with the following properties:
  - `html`: The HTML content to be rendered for the page.
  - `title`: The title of the page.
- `listLink` (optional): A function or an object used to generate a list of links when the route has multiple variations. If a function is provided, it will be executed once during the page's rendering process. It should return an object with properties representing the

 dynamic segments in the URL pattern.
- `beforeRender` (optional): A function that will be executed before the element is rendered.
- `afterRender` (optional): A function that will be executed after the element is rendered.
- `domTarget` (optional): The target element where the rendered content will be inserted. Use `document.body` or any valid DOM target.
- `innerHtml` (optional): Use this property if you only want to send data without rendering anything. In this case, the callback function can return `void` or any desired value.

> Note: use typescript for good developer.

## How create SSG
```astro
---
import { ROUTER_RULE } from "../router";
import { generateStaticUrl, callbackReturn } from "../../src";

export async function getStaticPaths() {
  const SSG = await generateStaticUrl(ROUTER_RULE);
  const LINK_FULL = [...SSG];
  const LINK = await generateStaticUrl(ROUTER_RULE, { NUM: 2 });
  SSG.push(ROUTER_RULE.NOT_FOUND);

  return SSG.map((CONTENT) => {
    const slug = CONTENT.url !== "/" ? CONTENT.url.replace(/^\//, "") : undefined;
    return {
      params: {
        slug,
      },
      props: { ...CONTENT, LINK_FULL, LINK },
    };
  });
}

const BASE_URL = ROUTER_RULE.BASE_URL;

interface AstroProps extends callbackReturn {
  LINK_FULL: callbackReturn[];
  LINK: callbackReturn[];
}

const { title, html, LINK_FULL, LINK } = Astro.props as AstroProps;
---
```

In the above code, we define a page called "How to Create SSG" using Astro. Here's an explanation of the code:

- The `getStaticPaths()` function is a function provided by Astro that generates the static paths based on the array list.
- The `generateStaticUrl()` function is from the `@muryp/router-dom` library. It generates a list of URLs that have been defined in the `listLink` property of `ROUTER_RULE`. It returns an object with properties including `html`, `title`, `url`, `domTarget`, `beforeRender`, `afterRender`, and `innerHtml`.
- Make sure to sort the URLs beforehand, especially for the home page. In Astro, the home page should have a value of `undefined` instead of `/`.
## How use for SPA
To create a Single Page Application (SPA), you can use the following TypeScript code:
```typescript
import { selectLink, watchUndoRedo } from '../../src'
import { ROUTER_RULE } from '../router'

selectLink(ROUTER_RULE)
watchUndoRedo(ROUTER_RULE)
```

Explanation of the code:

- The `selectLink()` function selects all anchor (`<a>`) elements. If the URL is local, clicking on the link will not trigger a full page reload. Instead, it will perform DOM manipulation based on the defined routing rules in `ROUTER_RULE`.
- The `watchUndoRedo()` function listens for the undo and redo actions performed by the user in the browser. If the URL is local, it will not trigger a full page reload. Instead, it will simulate clicking on the corresponding link based on the previous or next URL in the browsing history.

## Full Example
> for full example see on `/example`
