# Codex CLI browser workaround

Use Chrome or Brave from Codex CLI with your existing website sign-ins when Codex reports `The browser access host is unavailable` ([Codex issue #57641](https://github.com/openai/codex/issues/57641)).

**Requires** OpenAI’s Chrome plugin for ChatGPT and Codex, the [ChatGPT browser extension](https://learn.chatgpt.com/docs/chrome-extension#set-up-your-browser) installed in Chrome or Brave, and Codex’s `node_repl` JavaScript tool. The skill uses `node_repl` to start the browser client bundled with the plugin. 

The skill uses OpenAI’s bundled Chrome client directly, including its built-in API reference. Features depend on what the connected browser and tab expose. **This is identical to `@Chrome`.**

## Install

```sh
codex plugin marketplace add smith558/codex-browser-workaround &&
  codex plugin add browser-cli-workaround@browser-workarounds
```

## Try it

https://github.com/user-attachments/assets/9c149b96-c3e6-43d7-9f31-ed09792943c4

Paste this prompt into a new Codex CLI session.

```text
$browser-cli-workaround Open this practice form in Chrome.
https://www.selenium.dev/selenium/web/web-form.html
Enter sample text and submit the form.
```

On Linux with Chrome and Codex CLI 0.174.0, the form displayed **“Form submitted”** and **“Received!”**.

Codex can also select the skill automatically when your request matches its description.

For other reports of the same error, see [Chrome on Linux in Codex CLI and TUI (#62786)](https://github.com/openai/codex/issues/62786) and [Chrome on Windows in Codex CLI (#59300)](https://github.com/openai/codex/issues/59300).

Please star this repository to help maintain the workaround.
