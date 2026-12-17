# Fischer's Homebrew tap

Install my command-line tools with [Homebrew](https://brew.sh), on macOS or Linux:

```sh
brew install fschrhunt/tap/<tool>
```

| Formula | What it is |
| --- | --- |
| [`tap`](Formula/tap.rb) | [tap](https://github.com/fschrhunt/tap): an efficient MCP router for agents |
| [`drif`](Formula/drif.rb) | [drif](https://github.com/fschrhunt/drif): a terminal diff viewer for a worktree |
| [`rmt`](Formula/rmt.rb) | [rmt](https://github.com/fschrhunt/rmt): native program terminals connected to backends on another device |
| [`search`](Formula/search.rb) | [search](https://github.com/fschrhunt/search): simple web search and clean page reading for AI agents |

`brew upgrade` brings each tool's latest stable release; pre-releases never
reach this tap.

## How formulas get here

Each tool's release writes its formula and commits it here with
[`release/formula`](https://github.com/arocomputer/actions/tree/main/release), so a
formula always matches a published release and its checksums. Don't edit them
by hand: change the formula script in the tool's repository
(`.github/release/formula.sh`), and its next release brings the change.

[`check.yml`](.github/workflows/check.yml) installs, tests and audits every
formula on macOS and Linux on each change.

Problems with a tool belong in its own repository.
