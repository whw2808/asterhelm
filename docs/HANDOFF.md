# Asterhelm project handoff

This document is the entry point for an agent taking over Asterhelm. The maintained source of truth is the public GitHub repository, `https://github.com/whw2808/asterhelm`. The deployed personal instance has separate private configuration and runtime data. Make product changes in this repository and use fictional data in examples and tests.

## Project at a glance

Asterhelm is a self-hosted Personal Super Agent. A user speaks to one coordinator conversation. The coordinator routes work to registered agents across devices, tracks shared work and evidence, and returns results to that conversation. It also supports user-approved goal follow-up, scheduled and event-based reminders, an Android client, and a unified status board.

The routing approach was inspired by the DeepSeek Harness team's Super Agent research prototype. Asterhelm adapts the Router and Worker separation for personal, multi-device, multi-agent coordination. See the attribution in the project [README](../README.md).

## Read these first

1. [README](../README.md) explains the project's purpose and gives a quick local run.
2. [Self-hosting guide](self-hosting.md) covers configuration, device enrollment, planner setup, context sync and operations.
3. [Contributing guide](../CONTRIBUTING.md) defines branches, tests, pull requests and releases.
4. [Security policy](../SECURITY.md) describes how to report a security issue.

## Source map

| Area | Source | What it contains |
| --- | --- | --- |
| Coordinator and routing | `server/personal-service.mjs`, `server/personal-model.mjs`, `server/dispatch-authorization.mjs`, `server/router-policy.mjs` | Main chat loop, planner integration, intent hints and independent authorization of proposed effects. |
| Work and continuity | `server/personal-work.mjs`, `server/work-steering.mjs`, `server/work-wake.mjs`, `server/continuity.mjs`, `server/personal-flows.mjs` | Durable work identity, revisions, branch cancellation, cross-device handoffs and desktop updates. |
| Follow-up and reminders | `server/follow-goals.mjs`, `server/follow-routing.mjs`, `server/proactive-candidates.mjs`, `server/wake-rules.mjs` | Goal previews, candidate review, reminder rules and their evidence. |
| Broker and workers | `server/queue.mjs`, `server/broker.mjs`, `server/worker.mjs`, `server/registry.mjs`, `server/handoff.mjs` | Agent registration, task queue, device communication and artifact handoff. |
| Shared chat and board | `server/phone.mjs`, `server/mobile.js`, `server/mobile.css` | HTTPS phone API and browser chat/dashboard. |
| Android client | `android/` | Native shell, pairing, encrypted session storage, draft recovery and notifications. Start with [Android README](../android/README.md). |
| Project homepage | `docs/showcase/` | Static GitHub Pages site, including `index.html`, `showcase.js`, `style.css` and `assets/`. |
| Tests | `server/*.test.mjs`, `scripts/*.test.mjs`, `android/tests/` | Coordinator, routing, self-host setup and Android host tests. |

The public project introduction is the repository [README](../README.md). It links to the homepage and contains the project positioning, design attribution, screenshots, architecture summary and local quick start.

## Project homepage

The public homepage is [whw2808.github.io/asterhelm](https://whw2808.github.io/asterhelm/). Its editable source lives at `docs/showcase/`. The Pages workflow publishes that directory when changes to `docs/showcase/**` reach `main`; it can also be run manually from GitHub Actions. The site is static and has no separate build step.

Keep the screenshots and examples synthetic. Do not add personal conversation text, pairing links, machine names or private deployment details. After merging a site change, check the **Deploy project homepage** workflow before reporting the public page updated.

## Build and verify

Use Node.js 24. Run the full server and self-host suite from the repository root:

```sh
npm test
```

For Android changes, also follow `android/README.md`. The usual host checks are:

```sh
python3 android/build.py --test
node --test android/tests/android-host.test.mjs
```

The Pages site is plain static HTML, CSS, JavaScript and image assets. Preview `docs/showcase/index.html` locally when changing its layout, then verify the GitHub Pages workflow after the pull request merges.

## Current repository state

- `main` is at `dce3eea` (`Authorize routing effects from the current conversational intent`, PR #21).
- The latest full suite for this revision passed 259 tests. GitHub CI passed the server and Android checks for PR #21.
- The latest published release is `v1.4.0`, tagged at commit `0e55e60`. `main` contains merged work after that tag, so check `CHANGELOG.md`, `package.json`, Android versions and `CONTRIBUTING.md` before making any release claim or creating a new tag.
- The homepage source last changed in `8d57ff6`. The corresponding Pages workflow completed successfully. The latest merged routing work did not change homepage source.

These are a handoff snapshot, not a release promise. Re-check GitHub before acting on branch, CI, site or release status.

## Maintainer workflow

Start from the latest `main`, create a short-lived branch, make a focused change, update relevant docs and tests, and open a pull request. Use synthetic examples throughout. Wait for CI before merging. Follow `CONTRIBUTING.md` for release versioning and tags.

Do not copy local deployment configuration, database files, signing keys, pairing data, Codex histories or model credentials into the public repository or handoff artifacts. The project can be maintained and tested from the public source alone.
