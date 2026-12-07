---
name: browser-cli-workaround
description: Use in Codex CLI when Chrome or Brave browser discovery fails with "The browser access host is unavailable" or when the user asks for the bundled Chrome client workaround.
---

# Browser CLI workaround

Use the installed Chrome plugin through `node_repl` when the built-in browser connection fails or the user invokes this skill explicitly. In the persistent Node REPL, run:

```js
const { setupBrowserRuntime } = await import(
  `${nodeRepl.homeDir}/.codex/plugins/cache/openai-bundled/chrome/latest/scripts/browser-client.mjs`
);
const browserAgent = await setupBrowserRuntime();
const extensionBrowsers = (await browserAgent.browsers.list()).filter(
  (browser) => browser.type === "extension",
);
nodeRepl.write(extensionBrowsers);
```

Select the requested browser by its returned ID. If multiple profiles match, ask which one to use. Read `await browser.documentation()` after calling `browserAgent.browsers.get(id)`, then continue the requested task through that client.

If `node_repl`, the bundled client, or the requested browser is unavailable, report the specific blocker. Leave plugin files, browser permissions, and authorization settings intact.
