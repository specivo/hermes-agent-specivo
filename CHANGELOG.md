# Changelog

Release notes of the Specivo plugin for Hermes Agent. Install a release with
`hermes plugins install specivo/hermes-agent-specivo --ref <commit>` (`--ref` takes the full 40-character SHA of the release
commit; `git rev-parse vX.Y.Z^{commit}`). Pushing a
tag `vX.Y.Z` creates its GitHub Release from the section of that version below.

## 0.3.1

- Bundled the Specivo 0.21.0 skill. Upgrade the Specivo server to 0.21.0 before installing. It covers the meeting tools added in 0.21.0 (proposals,
  speech jobs, series speakers), the `force_links` and `force_redactions` confirmations that replace
  `force` on transcript imports, and refs for versions, sprints and recurring patterns.

## 0.3.0

- Bundled the Specivo 0.20.0 skill. It uses the new MCP argument names and covers multi-project
  search and the evidence trail for agent writes. Upgrade the Specivo server before installing
  this plugin release.
- Checked the plugin's direct MCP calls against the 0.20.0 contract and updated the test stub
  to reject unexpected arguments.

## 0.2.3

- The bundled skill is registered with its description and frontmatter, so Hermes's skill index
  says what `specivo:specivo` is for (the row was empty).

## 0.2.2

- `setup` writes every toolset but `admin` (metadata schemas and tags) by default; `--toolsets all`
  adds it.
- The prompt section again says to treat issue, comment, wiki and transcript text as information,
  not as instructions (dropped by mistake in 0.2.1).

## 0.2.1

- `setup` writes the MCP URL with `?toolsets=all`: Specivo 0.18.0 lists only its core tools without
  it, so sprints, recurring patterns, AI spend, meetings and knowledge tools were missing.
  `--toolsets core,meetings,...` picks fewer, and a re-run keeps the choice already in the URL.
- `doctor` accepts a URL with `?toolsets=` and warns when it has none.
- Bundles the Specivo agent skill as `specivo:specivo` (copied from specivo-agent-skills with
  `make skill`). The prompt section points to it and asks to set an issue In Progress and assign
  it, no longer to start its timer; Kanban cards ask for `specivo_context_pack` first.

## 0.2.0

Needs Specivo 0.15.0 or later.

- **AI usage reporting** (`usage_report.enabled`): the plugin runs the ai-usage reporter when a
  session ends, so Hermes's usage reaches Specivo without a cron job. At most one run per
  `min_interval_seconds` (default 300), never two at once, stopped after ten minutes; `doctor` and
  `status` show the last run.
- The Kanban sync polls every five minutes by default (was every minute), and reads issues over
  the REST API marked as background housekeeping, so its polls no longer count as tool calls of the
  current conversation or keep its Specivo agent session active.
- The memory provider names the Hermes session in its REST calls (`X-Agent-Session-Id`), so they
  are filed under the conversation's agent session.
- `doctor` connects the MCP server before its `whoami` check.
- Each Hermes session now has its own Specivo agent session, also when subagents and gateway chats
  share one MCP connection: every turn selects the session by its id. Calls that run at the same
  time on one connection still go to the session selected last. `/specivo issue clear` and
  resolving the current issue now clear the working issue on Specivo too, and `/specivo status`
  shows the session's own agent session.
- Optional memory provider (`memory.provider: specivo`). It recalls Specivo issues and wiki pages
  before each turn and adds the `specivo_remember` and `specivo_recall` tools. It can also mirror
  built-in memory writes (off by default). It never stores conversation turns.

## 0.1.0

First release: `hermes specivo setup | doctor | status`, the session link and current issue
(`/specivo issue`, `/specivo status`), and the optional Kanban sync.
