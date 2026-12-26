# AI assistant

Ask questions about your notes and review suggested changes, with a local model
or your own provider.

This is the optional [Denote](https://github.com/denote-io/denote) plugin
`denote.ai-assistant`. Its user guide is [guide.md](guide.md), also shown in
**Settings → Plugins**. The plugin only registers the isolated `assistant` tool;
the trusted host implementation is described in Denote's
[assistant reference](https://github.com/denote-io/denote/blob/main/docs/assistant.md).

## Install

The plugin needs Denote 1.1.15 or later, which is not released yet, and it is not
in Denote's built-in catalog yet. Until then, build the archive and load it in
Denote Development, as described under [Development](#development).

Once listed, enable **AI assistant** from **Settings → Plugins** in Denote. Denote
downloads the release archive pinned in its catalog, verifies its size and
SHA-256 digest, and only then loads the plugin in an isolated worker.

## Development

Use the Node.js version in `.node-version`.

```bash
npm ci
npm run typecheck
npm test
npm run check     # manifest, guide, and import boundaries
npm run package   # build, verify, and write .plugin-artifacts/denote.ai-assistant-<version>.tgz
```

`npm run dev` rebuilds `.plugin-dev/denote.ai-assistant.tgz` on every change. Load
it in Denote Development from **Settings → Plugins → Load local plugin archive**.
Disable the local plugin before loading rebuilt bytes with the same ID.

The build uses the [Denote plugin SDK](https://github.com/denote-io/denote-plugin-sdk)
and its `denote-plugin` command. The pinned Vite and Rolldown versions keep
archive bytes stable.

## Release

Published versions are immutable. To release a change:

1. Bump `version` in both `plugin.json` and `package.json`.
2. Merge to `main` with CI passing.
3. Run the **Release** workflow. It builds, verifies, and publishes
   `denote.ai-assistant-<version>.tgz` as the `v<version>` release asset.
4. Add or update the plugin's entry in Denote's catalog to the new release so
   the application offers it.

## License

[MIT](LICENSE).
