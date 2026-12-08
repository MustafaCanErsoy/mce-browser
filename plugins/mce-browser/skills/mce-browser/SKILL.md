---
name: mce-browser
description: Use in Codex CLI when Chrome or Brave discovery fails with "The browser access host is unavailable" or when asked to use an existing Chrome or Brave browser through the ChatGPT browser extension.
---

# MCE Browser

When using the ChatGPT browser extension, connect through the OpenAI bundled Chrome client and follow the current browser permissions and authorization rules. In the persistent Node REPL, run:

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

Match the requested Chrome or Brave browser against the returned browser family or name. For Chrome, use the profile the user named, or use `Codex Test` by default. If `Codex Test` is unavailable, report that and ask before selecting another profile. If multiple profiles match, ask which one to use. Select the confirmed profile by its returned ID. Read `await browser.documentation()` after calling `browserAgent.browsers.get(id)`, then continue the requested task through that client.

If `node_repl`, the bundled client, or the requested browser is unavailable, report the specific blocker. Leave plugin files, browser permissions, and authorization settings intact.
