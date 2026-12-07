# Codex CLI browser workaround for Chrome and Brave

Use your existing Chrome or Brave profile from Codex CLI when browser discovery reports `The browser access host is unavailable` ([Codex issue #57641](https://github.com/openai/codex/issues/57641)). The skill requires the ChatGPT browser extension, the bundled Chrome client, and the `node_repl` tool.

## Install

Replace `OWNER` with the GitHub account hosting this repository.

```sh
codex plugin marketplace add OWNER/codex-browser-workaround &&
  codex plugin add browser-cli-workaround@browser-workarounds
```

In Codex, run `$browser-cli-workaround` with your browser task. Codex can also select the skill when the request matches its description.

The workaround was verified with Chrome on Linux and Codex CLI 0.174.0. The original [Brave report](https://github.com/openai/codex/issues/57641?timeline_page=1#issuecomment-6701344387) covers Linux.

For other reports of the same error, see [Chrome on Linux in Codex CLI and TUI (#62786)](https://github.com/openai/codex/issues/62786) and [Chrome on Windows in Codex CLI (#59300)](https://github.com/openai/codex/issues/59300).

Please star this repository to help maintain the workaround.
