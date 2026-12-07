# Codex CLI browser workaround

Use Chrome or Brave from Codex CLI with your existing website sign-ins when Codex reports `The browser access host is unavailable` ([Codex issue #57641](https://github.com/openai/codex/issues/57641)).

The skill tells Codex to load the Chrome client that comes with the ChatGPT desktop app. It uses Codex’s `node_repl` JavaScript tool to run that client and connects to your browser through the ChatGPT browser extension.

## Install

```sh
codex plugin marketplace add smith558/codex-browser-workaround &&
  codex plugin add browser-cli-workaround@browser-workarounds
```

## Try it

Paste this into a new Codex session.

```text
$browser-cli-workaround Open https://www.selenium.dev/selenium/web/web-form.html in Chrome, enter sample text, and submit the form.
```

On Linux with Chrome and Codex CLI 0.174.0, the form displayed **“Form submitted”** and **“Received!”**.

For other reports of the same error, see [Chrome on Linux in Codex CLI and TUI (#62786)](https://github.com/openai/codex/issues/62786) and [Chrome on Windows in Codex CLI (#59300)](https://github.com/openai/codex/issues/59300).

Please star this repository to help maintain the workaround.
