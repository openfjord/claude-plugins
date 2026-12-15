# AGENTS.md

This repository is the `openfjord` marketplace of Claude Code plugins. It
holds the list of plugins, in `.claude-plugin/marketplace.json`, and
nothing else: no plugin lives here.

## Plugins live with their projects

- Each plugin lives in the repository of the project it belongs to, such
  as the `of-lang` plugin in `plugin/` of `openfjord/of-lang`. It changes
  together with that project.
- The marketplace points at it with a `git-subdir` source: the URL of the
  repository and the folder of the plugin.
- To add a plugin, add an entry to `marketplace.json` and a row to the table
  in `README.md`.

## Checks

Before every commit:

```bash
claude plugin validate .
```

## What publishes

- **A push to `main` publishes.** Claude Code reads the marketplace from the
  default branch, so every user who added it gets the change. Ask before
  every push.
- A plugin's own content publishes from its own repository, on the branch
  or tag that its entry here names (the default branch when it names none).
