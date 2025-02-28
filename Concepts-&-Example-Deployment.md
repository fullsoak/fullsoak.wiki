# Minimal project structure

Examples are available for [Deno](https://github.com/fullsoak/deno-examples), [Bun](https://github.com/fullsoak/bun-examples), [Node.js](https://github.com/fullsoak/nodejs-examples), and [Cloudflare Workers](https://github.com/fullsoak/cloudflare-workers-examples). Below is the minimal setup for Deno:

```
fullsoak-example
|_ src
|  |_ components
|  |  |_ Shared
|  |  |  |_ styles.css
|  |  |_ MyComponent
|  |     |_ index.tsx
|  |     |_ styles.css
|  |_ main.ts
|_ deno.jsonc
```


# Live Deployment

https://fullsoak.onrender.com | https://fullsoak-examples.deno.dev

![ssr-60-large-min](https://github.com/user-attachments/assets/a2fa7e69-0095-4d38-9d01-b0ee3560261d)

# Example Rendered HTML

<img width="850" alt="fullsoak-example-rendered-html" src="https://github.com/user-attachments/assets/c2b99d8e-7abf-48ae-ad17-9d4355a03a73" />

# Example JS mount point per HTML document

<img width="935" alt="fullsoak-example-mount-js" src="https://github.com/user-attachments/assets/dfa7264c-87cb-495c-ad9c-cb2016249ade" />

# Example lazy-loaded TSX component

<img width="1000" alt="fullsoak-example-lazy-loaded-tsx" src="https://github.com/user-attachments/assets/3e27a3ad-e4dd-4709-a6f1-cb18efb201a7" />

# Framework Registry

https://jsr.io/@fullsoak/fullsoak

# Concepts

## no build

It means "no bundling": we don't bundle the app into a single client bundle (and/or server bundle) - we throw away all build configs (webpack.client.config, webpack.server.config, tsconfig, presets, plugins, etc.). Instead, we run a `main.ts` file as-is. Each web page is rendered as a separate HTML document which loads its own `.js` file (served by the framework itself), just like websites in the 90s.

The components (ie `.tsx` files) can be requested directly on-the-fly (e.g. for "lazy loading" - if we choose to do so), thanks to the [import map spec](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap):

<img width="1075" alt="fullsoak-example-lazy-loaded-component" src="https://github.com/user-attachments/assets/a00ff754-3f46-4edf-ade1-345b3fa4d978" />


Note that we still keep the following techniques:
- transpiling from JSX to vanilla JS (which we can drop if we don't want to use JSX)
- minifying / uglifying / mangling

## SSR

Server-side rendering: back to the 90s - a single HTTP request is served by a single response with `text/html` content. JavaScript and CSS files are linked in as standard HTML specs.

Hydration: adding interactivity to the pure HTTP content. This concept is popular among React / Preact communities but is reasonably a generic concept.

## TypeScript runtimes

Environments where we can invoke a TypeScript (`.ts`) file directly without first _explicitly_ transpiling it into vanilla JavaScript. At writing time, the major players in the market are:
- [Deno](https://deno.com/)
- [Bun](https://bun.sh/)
- [Node.js](https://nodejs.org/en/learn/typescript/run-natively) (later versions and/or with [tsx](https://tsx.is))

FullSoak framework aims to support all major runtimes: [Deno](https://github.com/fullsoak/deno-examples), [Node.js](https://github.com/fullsoak/nodejs-examples), [Bun](https://github.com/fullsoak/bun-examples), and [Cloudflare Workers](https://github.com/fullsoak/cloudflare-workers-examples) (experimental) are covered. The "no build config" commitment is held on the Deno setup while provided on the "best effort" basis for other setups.
