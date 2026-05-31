# Contributing

Thanks for your interest in improving LLMTest MCP Server! This is a small project, so the process is intentionally lightweight.

## Getting started

This repository is an [MCP](https://modelcontextprotocol.io) server that proxies the [LLMTest.io](https://llmtest.io) API, exposing benchmarking and cost-savings tools to MCP-compatible clients (Claude Code, Cursor, Windsurf, etc.).

For installation and configuration instructions, see the [README](./README.md). You'll need Node.js and an `LLMTEST_API_KEY` to run the server locally:

```bash
npm install
LLMTEST_API_KEY=llmt_your_key_here ./bin.js
```

## Reporting issues

Please [open a GitHub issue](https://github.com/tjacquesson/llmtest-mcp/issues) and include:

- A clear description of the problem and reproduction steps.
- Which MCP client you're using (Claude Desktop, Claude Code, Cursor, Windsurf, etc.) and its version.
- Node.js version (`node --version`) and the `llmtest-mcp` version.
- Any relevant logs or error output (with secrets redacted).

## Submitting changes

1. Fork the repo and create a topic branch from `main`:

   ```bash
   git checkout -b my-fix
   ```

2. Make your change. Keep diffs focused and follow the style of the surrounding code.

3. Run any lint/test commands defined in [`package.json`](./package.json) before pushing. If new scripts have been added (e.g. `npm test`, `npm run lint`), run them and make sure they pass.

4. Verify the server still starts cleanly:

   ```bash
   node --check mcp.js
   ```

5. Open a pull request against `main` with a short description of the change and any testing you performed.

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
