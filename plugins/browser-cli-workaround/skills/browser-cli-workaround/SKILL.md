---
name: browser-cli-workaround
description: Use in Codex CLI when Chrome or Brave discovery fails with "The browser access host is unavailable" or when asked to use an existing Chrome or Brave browser through the ChatGPT browser extension.
---

# Browser CLI workaround

For a routine browser request, try the normal connection first. Use the installed Chrome plugin through `node_repl` if it reports this error or the user explicitly requests the workaround. In the persistent Node REPL, run:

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

Match the requested Chrome or Brave browser against the returned browser family or name and select it by its returned ID. If multiple profiles match, ask which one to use. Read `await browser.documentation()` after calling `browserAgent.browsers.get(id)`, then continue the requested task through that client.

If `node_repl`, the bundled client, or the requested browser is unavailable, report the specific blocker. Leave plugin files, browser permissions, and authorization settings intact.
