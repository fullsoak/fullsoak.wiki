# When using Isomorphic Components + SSR, I got an empty page on any route that I request

When this happens, check the actual response. If you get a <ins>200 response</ins> with only the `<!doctype html>` part in the content body, it is a sign that some internal dependencies are being messed up. A suggested fix would be to:
1. remove `node_modules` folder
2. remove `deno.lock` file
3. start the app again (e.g. `deno run -A src/main.ts`)

# My issue isn't listed here

If the information on this wiki page doesn't help you, please feel free to ask in our [Discord channel](https://discord.gg/hzGsVVKy2N) or create a [GitHub issue](https://github.com/fullsoak/fullsoak/issues/new).