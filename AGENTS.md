# AGENTS.md

This repository is the `openfjord` marketplace of Claude Code plugins. It
holds the list of plugins, in `.claude-plugin/marketplace.json`, and
nothing else: no plugin lives here.

## Plugins live with their projects, and publish with their releases

- Each plugin lives in the repository of the project it belongs to, such
  as the `of-lang` plugin in `plugin/` of `openfjord/of-lang`. It changes
  together with that project.
- **A plugin is published only by a release of its project.** Its entry
  here is a `git-subdir` source that names the release tag in `ref`:

  ```json
  {
    "name": "of-lang",
    "description": "…",
    "source": {
      "source": "git-subdir",
      "url": "https://github.com/openfjord/of-lang.git",
      "path": "plugin",
      "ref": "vX.Y.Z"
    }
  }
  ```

  Never leave out `ref`, and never name a branch: without a tag, users get
  whatever is on the branch, release or not.
- A plugin is listed here only from the first release of its project that
  holds it. Each later release changes `ref` to its tag. The project's
  release steps say when.
- Keep the table in `README.md` in step with `marketplace.json`.

## Checks

Before every commit:

```bash
claude plugin validate .
```

The check does not tell whether `ref` and `path` exist. Before you push a
new `ref`, install from this folder in a separate Claude Code config, so
that your own is not changed:

```bash
export CLAUDE_CONFIG_DIR="$(mktemp -d)"
claude plugin marketplace add "$PWD"
claude plugin install <plugin>@openfjord
```

## What publishes

- **A push to `main` publishes.** Claude Code reads the marketplace from the
  default branch, so every user who added it gets the change. Push only as
  part of a project's release, or when asked.
