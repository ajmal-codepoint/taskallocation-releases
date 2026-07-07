# TaskFlow Releases

This repository hosts published releases and auto-update feeds for
[TaskFlow](https://github.com/ajmal-codepoint/taskallocation) — it does not
contain any application source code.

Builds are published here via `electron-builder`/`electron-updater`
(`npm run publish` in the main TaskFlow repo), which targets:

```json
"publish": {
  "provider": "github",
  "owner": "ajmal-codepoint",
  "repo": "taskallocation-releases"
}
```

Installers and update metadata (`latest.yml`, etc.) show up under this
repo's [Releases](../../releases) page once published.
