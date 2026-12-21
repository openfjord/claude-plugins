# OpenFjord plugins for Claude Code

The `openfjord` marketplace of [Claude Code](https://claude.com/claude-code)
plugins. This repository holds only the list of plugins. Each plugin lives
in the repository of the project it belongs to, and is published here only
with a release of that project.

## Install

In Claude Code:

```
/plugin marketplace add openfjord/claude-plugins
/plugin install <plugin>@openfjord
```

## Plugins

| Plugin | Release | Holds |
|---|---|---|
| `of-lang` | [`openfjord/of-lang`](https://github.com/openfjord/of-lang) v0.6.1 | Skills that write models in the [OpenFjord modeling language](https://lang.openfjord.io/): `specs-to-model` turns specs into a model, `code-to-model` turns an existing codebase into one, and `write-of-lang` writes of-lang in the syntax that the installed tool serves |
