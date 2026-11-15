# astraler-plugins

One Claude Code marketplace for Astraler's plugins. Each plugin lives in its own repo; this repo only lists them.

```
/plugin marketplace add thientranhung/astraler-plugins
/plugin install astraler-knowledge@astraler-plugins --scope project
```

| Plugin | Repo | What it does |
|---|---|---|
| `astraler-knowledge` | `thientranhung/astraler-knowledge-plugin` (`plugins/astraler-knowledge`) | Ask Astraler knowledge, build a project's knowledge, pack batches |
| `astraler-document` | not listed yet (its repo is not on GitHub) | Write documentation from code, docs site |

The repos are private: installing needs a GitHub account with access (`gh auth login`).
When a plugin's version changes, change it here too.
