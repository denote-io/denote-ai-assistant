# AI assistant

Ask questions about your notes and review suggested changes, with a local model
or your own provider.

This is the optional [Denote](https://github.com/denote-io/denote) plugin
`denote.ai-assistant`. Its user guide is [guide.md](guide.md), also shown in
**Settings → Plugins**. The plugin only registers the isolated `assistant` tool;
the trusted host implementation is described in Denote's
[assistant reference](https://github.com/denote-io/denote/blob/main/docs/assistant.md).

## Development

Use the Node.js version in `.node-version`, then run `npm ci`,
`npm run typecheck`, `npm test`, `npm run check`, and `npm run package`.
`npm run dev` rebuilds `.plugin-dev/denote.ai-assistant.tgz` for **Settings →
Plugins → Load local plugin archive**. See the
[Denote plugin SDK](https://github.com/denote-io/denote-plugin-sdk).

## Release

Bump `version` in `plugin.json` and `package.json` together, merge with CI
passing, then run the **Release** workflow. Published versions are immutable.

## License

[MIT](LICENSE)
