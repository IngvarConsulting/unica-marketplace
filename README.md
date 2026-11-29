# Unica marketplace

Install [Unica](https://github.com/IngvarConsulting/unica) to work with
1C:Enterprise configuration files in Claude Code, Codex, ZCode, or DeepSeek Harness (DSH).

## Install and update

Choose your agent to open its installation steps. Each guide also shows how to
update Unica, switch channels, and open your project folder.

| Agent | Installation guide |
| --- | --- |
| Claude Code | [Install in Claude Code](https://ingvarconsulting.github.io/unica/index.html#claude) |
| Codex | [Install in Codex](https://ingvarconsulting.github.io/unica/index.html#codex) |
| ZCode | [Install in ZCode](https://ingvarconsulting.github.io/unica/index.html#zcode) |
| DeepSeek Harness | [Install in DSH](https://ingvarconsulting.github.io/unica/index.html#dsh) |

To try a release candidate, follow the [next channel guide](https://ingvarconsulting.github.io/unica/next.html).
On first use, Unica downloads and verifies the runtime for your platform. Later
sessions reuse the cached runtime.

## Pin an exact version in Codex or Claude Code

Add the marketplace by branch to follow a channel, or by tag to stay on one
version:

- **Branch** — `--ref main` for Codex and no suffix for Claude Code serve the
  latest stable release; `--ref next` and `#next` serve the latest release of
  the [candidate channel](#release-candidates). Updating the marketplace brings
  the channel's next release.
- **Tag** — `--ref vX.Y.Z` for Codex and `#vX.Y.Z` for Claude Code install
  exactly X.Y.Z and stay there. A candidate's tag carries the `next` catalog,
  so its plugin is `unica@unica-next`.

```sh
codex plugin marketplace add IngvarConsulting/unica-marketplace --ref v0.13.0-rc.6
codex plugin add unica@unica-next
```

```sh
claude plugin marketplace add IngvarConsulting/unica-marketplace#v0.13.0-rc.6
claude plugin install unica@unica-next
```

Tags `v0.9.1` through `v0.13.0-rc.5` name the staging commit, whose catalogs
still named the previous version, so they install that version instead of
their own. From `v0.13.0-rc.6` on, a tag
installs its own version.

A marketplace with the same name (`unica` or `unica-next`) that is already
added by branch must be removed before it is added by tag. Use the name in
use — `unica` for a stable tag, `unica-next` for a candidate:

```sh
codex plugin marketplace remove <unica|unica-next>
claude plugin marketplace remove <unica|unica-next>
```

## Release candidates

Release candidates (`X.Y.Z-rc.N`) are served only by the `next` branch, as a
separate marketplace named `unica-next`; the `main` catalogs never name a
candidate. The channel holds the newest published version, so its subscribers
receive the full release through the same update that brought the candidate.
Keep only one of `unica@unica` and `unica@unica-next` installed: both start an
MCP server named `unica`. Skip the `remove` or `uninstall` line when the stable
plugin is not installed.

```sh
codex plugin marketplace add IngvarConsulting/unica-marketplace --ref next
codex plugin remove unica@unica
codex plugin add unica@unica-next
```

```sh
claude plugin marketplace add IngvarConsulting/unica-marketplace#next
claude plugin uninstall unica@unica
claude plugin install unica@unica-next
```

Follow the [update instructions](https://ingvarconsulting.github.io/unica/next.html#install), with `unica-next` for the marketplace and
`unica@unica-next` for the plugin. To return to stable releases, remove
`unica@unica-next` and add `unica@unica` again.

## Uninstall

In ZCode, remove Unica in **Settings → Plugins**. In DSH, remove it in **Plugins → Installed**. For Codex and Claude Code, use the commands below.

```sh
codex plugin remove unica@unica
codex plugin marketplace remove unica
```

```sh
claude plugin uninstall unica@unica
claude plugin marketplace remove unica
```

## Delivery contract

The Codex, Claude Code, and ZCode catalogs point at immutable version tags. DSH reads the index for its channel. Each version in the [next index](https://raw.githubusercontent.com/IngvarConsulting/unica-marketplace/refs/heads/next/index.json) pins the Git commit and package directory. The Unica publishing pipeline
stages a release in `plugins/unica` first, without touching a catalog, and
marks that commit with the candidate anchor `candidate-vX.Y.Z`; its install and
upgrade checks resolve the anchor. Only after they pass does a promotion commit
update the two tag-based catalogs of the channel, `.agents/plugins/marketplace.json` for
Codex and `.claude-plugin/marketplace.json` for Claude Code and ZCode. The version tag
`vX.Y.Z` is created on that promotion commit and pushed atomically with the
branch, so the catalogs inside a tag always name the tag itself. A stable
release is tagged on `main`, a candidate on `next`. See
[MIGRATION.md](MIGRATION.md) for transition details.

The `next` branch carries the candidate channel. Its two tag-based catalogs, named
`unica-next`, point at the immutable tag of the newest candidate or stable
release and are never older than the `main` catalogs: a stable release pushes
`main`, its tag and `next` in one atomic push, and leaves `next` alone only
when it already serves a newer candidate. Everything else on `next`
follows `main`: each publication to it brings over the scripts and workflows,
so edit them on `main` only. The consumer install, seed and legacy migration
checks of this repository cover the stable catalog; the publishing pipeline
installs every candidate fresh and upgrades to it with Codex on macOS, Linux
and Windows before `next` moves.
