# When using Isomorphic Components + SSR, I got an empty page on any route that I request

When this happens, check the actual response. If you get a <ins>200 response</ins> with only the `<!doctype html>` part in the content body, it is a sign that some internal dependencies are being messed up. A suggested fix would be to:
1. remove `node_modules` folder
2. remove `deno.lock` file
3. start the app again (e.g. `deno run -A src/main.ts`)

# I got "Loading unprepared module: npm:preact@^x.x.x" error

It is unclear when one might run into this issue. For example it was seen during a test:
<img width="605" alt="loading-unprepared-module" src="https://github.com/user-attachments/assets/7e06b9db-50f8-4be0-a264-8a5a8b33841b" />


If it happens to you, simply open the file `deno.json(c)` (or an equivalent file for your project) and edit the `import` value for `preact` to match the **exact value** packaged for the version of FullSoak you're using ([example for 0.12.1](https://jsr.io/@fullsoak/fullsoak/0.12.1/deno.jsonc#L25)). Note that "exact" here means <ins>character by character</ins>. For instance: if you have a caret (`^`) and the package doesn't have, you should remove it (and vice-versa).

# Cannot read properties of undefined (reading '__H')

If you ever got this error from the process log:
```
[uncaught application error]: TypeError - Cannot read properties of undefined (reading '__H')
```

It may be a sign that the `preact` module in the system cache is outdated. Suggested solution:
- if it's Deno, try removing the `deno.lock` file and retry
- if it's Node.js, Bun, CloudflareWorkers, or any scenario where you see a `node_modules` folder on your system (including when using Deno), try removing the `node_modules` folder and retry

# My issue isn't listed here

If the information on this wiki page doesn't help you, please feel free to ask in our [Discord channel](https://discord.gg/hzGsVVKy2N) or create a [GitHub issue](https://github.com/fullsoak/fullsoak/issues/new).