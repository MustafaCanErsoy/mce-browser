# MCE Browser

MCE Browser gives Codex CLI access to Chrome or Brave through the browser client bundled with OpenAI's Chrome plugin. It requires the [ChatGPT browser extension](https://learn.chatgpt.com/docs/chrome-extension#set-up-your-browser) and the Codex `node_repl` tool.

## Install

Replace `<reviewed-commit-sha>` with the full SHA of the version you reviewed.

```sh
codex plugin marketplace add MustafaCanErsoy/mce-browser --ref "<reviewed-commit-sha>"
codex plugin add mce-browser@mce-browser
```

In a new Codex session, invoke `$mce-browser:mce-browser` when requesting access through the extension. For Chrome, the default profile is `Codex Test`. If that profile is unavailable, Codex asks before selecting another one.
