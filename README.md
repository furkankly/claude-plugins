# claude-plugins

My plugins for [Claude Code](https://claude.com/claude-code), as one
marketplace. Add it once, and install any of them by name.

```bash
claude plugin marketplace add furkankly/claude-plugins
```

## Plugins

| Plugin | What it does | Install |
| :- | :- | :- |
| [ligament](https://github.com/furkankly/ligament) | Draws the mermaid diagrams an agent writes, in the transcript, and opens them as a canvas you can rewire and send back. | `claude plugin install ligament@furkankly` |

### ligament

The plugin runs an engine that is installed on its own, with a Rust toolchain
(or `brew install furkankly/tap/ligament`):

```bash
cargo install ligament
claude plugin install ligament@furkankly
```

[Its README](https://github.com/furkankly/ligament#readme) has the rest: the
canvas's keys, how versions are counted, and its options.

## Updating

```bash
claude plugin marketplace update furkankly
claude plugin update ligament
```

Claude Code does not update a marketplace it did not ship with unless asked
to. Turn that on under `/plugin`, in Marketplaces, to have it follow new
releases.

## How this repository works

It holds no plugin. [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)
lists each one and says which repository it lives in, and Claude Code fetches
it from there. An entry follows its plugin's default branch, so a release
happens in the plugin's own repository, and this one changes only when a
plugin is added or removed.

## License

[MIT](LICENSE). Each plugin carries its own.
