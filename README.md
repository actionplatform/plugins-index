<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">plugins-index</h1>

<p align="center">
  <strong>The official index of Action Platform plugins: discoverable, with every host and variable declared before you install.</strong>
</p>

<p align="center">
  <a href="https://github.com/actionplatform/plugins-index/actions/workflows/index.yml"><img alt="index" src="https://img.shields.io/github/actions/workflow/status/actionplatform/plugins-index/index.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=index"></a>
  <a href="https://github.com/actionplatform/plugins-index/actions/workflows/drift.yml"><img alt="drift" src="https://img.shields.io/github/actions/workflow/status/actionplatform/plugins-index/drift.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=drift"></a>
  <a href="https://github.com/actionplatform/plugins-index/blob/main/LICENSE"><img alt="license" src="https://img.shields.io/badge/license-Apache--2.0-2ea44f?style=flat-square"></a>
</p>

---

Everything in [Action Platform](https://github.com/actionplatform/action-platform) is a plugin: deploy targets, CI runners, access providers, overlays. A plugin you cannot discover, or cannot trust before installing, is a plugin nobody installs. **plugins-index** is the official index: one `plugins/<slug>.json` per plugin, served from this repository's raw files, with every host the plugin talks to and every environment variable it reads declared up front and shown by the CLI before it installs. A nightly check fails when an entry falls behind its repository's newest release.

## What you get

`action-platform plugin search <slug>` and `plugin install <slug>` read this index; any other index can be added with `plugin index add <url>`. The hosted platform's marketplace reads the aggregate [`index.json`](index.json).

| Plugin | Does | Verified | PyPI |
|--------|------|:--------:|------|
| [`aws-lambda`](https://github.com/actionplatform/apx-aws-lambda) | Deploy to AWS Lambda with SAM behind the Lambda Web Adapter | yes | [`apx-aws-lambda`](https://pypi.org/project/apx-aws-lambda/) |
| [`dokploy`](https://github.com/actionplatform/apx-dokploy) | Deploy to Dokploy from a published Docker image | no | [`apx-dokploy`](https://pypi.org/project/apx-dokploy/) |
| [`example`](https://github.com/actionplatform/apx-example) | Template plugin: a tool, a command, a deploy target, an overlay, a release strategy, stricter git-flow | yes | [`apx-example`](https://pypi.org/project/apx-example/) |
| [`jenkins`](https://github.com/actionplatform/apx-jenkins) | Jenkins as CI runner for deploys and Run CI, access, read-only job tools | no | [`apx-jenkins`](https://pypi.org/project/apx-jenkins/) |
| [`sentry`](https://github.com/actionplatform/apx-sentry) | Manage who belongs to a Sentry organization and its teams through Connect Sentry, no pasted token; read a release's new issues and the errors after a deploy | no | [`apx-sentry`](https://pypi.org/project/apx-sentry/) |

## Use it

```bash
action-platform plugin search aws-lambda
action-platform plugin install aws-lambda
```

## How it fits in Action Platform

The CLI reads `https://raw.githubusercontent.com/actionplatform/plugins-index/main/plugins/<slug>.json` and the platform reads `https://raw.githubusercontent.com/actionplatform/plugins-index/main/index.json`. Plugins plug into the platform's entry-point groups — see [plugins](https://github.com/actionplatform/action-platform/blob/master/docs/use_plugins.md).

## Add a plugin

Open a pull request with `plugins/<slug>.json`:

```json
{
  "name": "slug",
  "description": "One line",
  "author": "you",
  "verified": false,
  "repo": "https://github.com/you/apx-slug",
  "pypi": "apx-slug",
  "latest": "1.0.0",
  "min_core": "0.16",
  "needs": ["net: api.example.com", "env: EXAMPLE_TOKEN"],
  "tags": ["notification"]
}
```

- `pypi` must start with `apx-` (Action Platform extension); the slug must not collide with a core tool or a reserved word (`core platform official admin system test internal github`).
- `needs` lists every host the plugin talks to and every environment variable it reads; the CLI shows it before installing.
- `verified` is set by a reviewer after reading the code: no side effects at import, no monkey-patching of `action_platform.*`, `needs` complete. Leave it `false` in the pull request.
- A new version is a pull request bumping `latest`; a nightly check (`scripts/check_drift.py`) fails when an entry's `latest` differs from its repository's newest GitHub release.
- Run `python scripts/build_index.py` after any change: `index.json` at the root aggregates every plugin and is what the hosted platform's marketplace reads; CI refuses a stale one.

Rules for plugin authors: [writing a plugin](https://github.com/actionplatform/action-platform/blob/master/docs/contribute_plugins.md).

## Contributing

Read [CONTRIBUTING.md](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md) in the main repository first — git-flow branches, Conventional Commits, one pull request per change. Vulnerabilities go through [SECURITY.md](https://github.com/actionplatform/action-platform/blob/master/SECURITY.md), never through a public issue.

## License

Apache 2.0 — see [LICENSE](LICENSE).
