# OpenFjord plugins for Claude Code

The `openfjord` marketplace of [Claude Code](https://claude.com/claude-code)
plugins. This repository holds only the list of plugins. Each plugin lives
in the repository of the project it belongs to, so that it changes together
with that project.

## Install

In Claude Code:

```
/plugin marketplace add openfjord/claude-plugins
/plugin install of-lang@openfjord
```

## Plugins

| Plugin | What it gives | Where it lives |
|---|---|---|
| `of-lang` | Skills that write models in the [OpenFjord modeling language](https://lang.openfjord.io/): `specs-to-model` turns specs into a model, and `code-to-model` turns an existing codebase into a model. | [`openfjord/of-lang`](https://github.com/openfjord/of-lang), in `plugin/` |
