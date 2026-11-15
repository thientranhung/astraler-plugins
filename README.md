# astraler-plugins

One Claude Code marketplace for Astraler's plugins. Each plugin lives in its own repo; this repo only lists them.

```
/plugin marketplace add thientranhung/astraler-plugins
/plugin install astraler-knowledge@astraler-plugins --scope project   # ask and build company knowledge
/plugin install astraler-document@astraler-plugins --scope project    # write the project's docs
/plugin install astra-mobile-method@astraler-plugins --scope local    # mobile PMs, in each app folder
```

Install either or both. `astraler-document` reads company standards through `astraler-knowledge` when it is installed.

| Plugin | Repo | What it does |
|---|---|---|
| `astraler-knowledge` | `thientranhung/astraler-knowledge-plugin` (`plugins/astraler-knowledge`) | Ask Astraler knowledge, build a project's knowledge, pack batches |
| `astraler-document` | `thientranhung/astraler-document-plugin` (`plugins/astraler-document`) | Write documentation by reader role (backend, design, mobile dev, product) from the project's sources, bilingual docs site, check harness |
| `astra-mobile-method` | `thientranhung/astra-mobile-method` (`plugins/astra-mobile-method`) | The mobile PM method: stage guide, PRD, bets, experiments, analytics skills; installs astraler-knowledge with it |

The repos are private: installing needs a GitHub account with access (`gh auth login`).
When a plugin's version changes, change it here too. Each plugin's session edits only its own entry and row.
