# Agent Bridge

Delegate review and research between Claude Code and Codex from your terminal or an agent's shell tool. SQLite keeps workflows, sessions, results, and inbox messages between runs.

**No persistent server.** Commands run on demand. A background worker exists only while its task runs, then exits. Codex workers also use `--no-daemon`.

## Requirements

- Node.js 24.10 or newer (native TypeScript and `node:sqlite`).
- The `codex` and/or `claude` CLI on PATH, already authenticated. The bridge uses their normal authentication; it does not store credentials.
- macOS or Linux for detached workers and process-group cleanup.

Run from this checkout:

```sh
nvm use
node src/cli.ts doctor
node src/cli.ts --help
```

If you don't use nvm, select Node 24.10+ with your version manager. `node --version` must report the selected version; this machine also has an older system Node installation.

The bridge runs whichever `codex` and `claude` come first on the PATH it inherits, and `doctor` reports their versions. With several Node versions installed, each can carry its own global Codex, so the one that wins can change with the active Node. If `doctor` shows the wrong Codex, put a small wrapper early on PATH (for example `~/.local/bin/codex`) that runs the Codex you want with the Node it was installed under:

```sh
#!/bin/sh
exec "/path/to/node24/bin/node" "/path/to/node24/lib/node_modules/@openai/codex/bin/codex.js" "$@"
```

Make it executable (`chmod +x ~/.local/bin/codex`), or PATH lookup skips it. Put its folder on PATH as an absolute path: workers start in the task's repository, so a relative entry such as `.local/bin` finds a different file there, or none. A shell function or alias named `codex` doesn't help either, because workers start without your interactive shell. Run `doctor` again to confirm the version.

There are no runtime npm dependencies. For development:

```sh
npm ci
npm run typecheck
npm test
```

## Give it to your agent

Tell Claude or Codex:

> Read `skills/agent-bridge/SKILL.md` in this checkout. Register this conversation for my current workflow, then use the bridge to delegate the review to Codex with model `gpt-6-astra`. Retrieve the review and show me the findings.

Use the absolute path to this checkout in another repository. The portable skill is bundled, not installed into your global agent configuration automatically.

## Sessions and workflows

A workflow groups related assignments in one repository. A session is a conversation. A task is one assignment in that conversation. Delegation records both the requesting session and its worker session so results have a destination.

Either harness can discover existing local conversations, including ones started outside the bridge:

```sh
node src/cli.ts session discover
node src/cli.ts session discover --repo /absolute/path/to/repo
node src/cli.ts session discover --provider claude --active
```

Discovery returns metadata and explicit matches to bridge sessions/workflows. Claude's CLI exposes active interactive sessions and active/completed background sessions, not a full archive of every historical chat. Codex discovery queries stored thread metadata through a temporary stdio process that exits after the request. It reports live status as unknown when it cannot establish what another Codex runtime is executing. Check the returned source diagnostics; an empty `--active` result does not prove that no Codex conversations are running.

Both harnesses should use the same provider homes. Optional `codexHome` and `claudeConfigDir` fields in `<AGENT_BRIDGE_HOME>/discovery.json` select stable sources; the default bridge home is described below. For a one-off override, append `--codex-home PATH` or `--claude-config-dir PATH` to discovery. Without configured overrides, provider environment variables/defaults apply. The bridge never edits provider configuration or starts a persistent server for discovery.

Register your initiating conversation and retain its returned ID:

```sh
node src/cli.ts session register \
  --provider claude --repo /absolute/path/to/repo \
  --workflow pr-142 --role implementer
```

Manually registered sessions are **last-seen records**, not proof of a live process. A native session ID is optional; it does not authorize the bridge to resume that interactive conversation. Only workers created by the bridge can be resumed through `follow-up`.

Submit a review using the returned session ID:

```sh
node src/cli.ts submit \
  --provider codex --model gpt-6-astra \
  --repo /absolute/path/to/repo --from SESSION_ID \
  --prompt 'Review the current checkout. Report concrete bugs with file and line references. Do not edit files or post comments.'
```

Submission waits by default. Add `--background` to receive a task ID immediately. Use `--prompt-file /path/to/request.md` instead of `--prompt` for a longer brief.

`session start` is an alias for `submit` with the same flags. It makes the new-session action explicit:

```sh
node src/cli.ts session start \
  --provider codex --model gpt-6-astra \
  --repo /absolute/path/to/repo --from SESSION_ID \
  --prompt 'Review the current checkout and return findings only.'

node src/cli.ts session start \
  --provider claude --repo /absolute/path/to/repo \
  --from SESSION_ID --prompt 'Read the project documentation and summarize open questions.' \
  --background
```

These are managed worker conversations, not new desktop windows. A discovered external session remains externally owned; use `follow-up` only for a bridge-managed worker.

Use task and session IDs from JSON responses:

```sh
node src/cli.ts status TASK_ID
node src/cli.ts result TASK_ID
node src/cli.ts list --active
node src/cli.ts context --session SESSION_ID
node src/cli.ts inbox --session SESSION_ID
node src/cli.ts ack --session SESSION_ID --message MESSAGE_ID
node src/cli.ts send --from SESSION_ID --to PEER_SESSION_ID --message 'Please check the retry behavior.'
node src/cli.ts follow-up TASK_ID --prompt 'Explain the first finding in more detail.'
```

The inbox retains messages until explicit acknowledgment; reading it never discards results. Follow-ups reuse the managed conversation, workflow, and original requester. They cannot run concurrently in the same worker session. An interrupted worker session cannot be resumed through an older task either; start a new assignment after checking the interruption.

Commands return JSON (help is text). Waiting submission returns one final JSON document; background submission returns one task document immediately. `result` and `status` include `currentHead` and `commitReviewStatus` (`current`, `changed`, or `unavailable`) to compare the checkout against the reviewed commit. Use `--timeout 120000` for a two-minute task deadline; values are milliseconds. Append `--home PATH` after the command to select a state directory for that invocation.

`doctor` checks Node, SQLite initialization, and provider executable versions. It does not call a model or verify model access. Node 24 may print its experimental SQLite warning on stderr; JSON remains on stdout.

## What persists

State defaults to `~/.local/share/agent-bridge`. Set `AGENT_BRIDGE_HOME` or use `--home` to choose another location. Both harnesses must use the same location to discover each other's bridge workflows.

SQLite stores session relationships, task states, events, and inbox messages. Task artifacts include prompts, provider event logs, diagnostics, and results. Keep this directory private; it may contain your source code or research. It is separate from the Git repository and is not uploaded by the bridge.

Workers maintain leases while running. After an interruption, the next bridge inspection reconciles expired work once; it does not restart providers automatically. A late worker cannot overwrite an interrupted task as successful. A task has a finite timeout, with a 20-minute default.

## First-version boundaries

- Background completion does not wake an idle conversation. The initiating agent checks at workflow checkpoints or waits for its result.
- `session list` covers bridge registrations; `session discover` queries the supported local providers. It does not enumerate every remote/cloud chat or expose full transcripts.
- The caller prepares the checkout for a review. The bridge records commit metadata; it does not fetch a PR or create an isolated worktree. Avoid changing the checkout during a review. Uncommitted edits are not uniquely identified by a commit SHA.
- Workers are configured for read-only work. Codex uses its read-only sandbox. Claude exposes Read/Grep/Glob through its harness; trusted local configuration and hooks still apply. This is not an OS sandbox for untrusted repositories.
- Documents, images, web access, and connectors depend on the worker's configured tools. Desktop-tool parity is not implied.
- No automatic GitHub comments, fixes, merges, retries, or model substitutions.

See [design](docs/DESIGN.md), [implementation plan](docs/PLAN.md), [provider contracts](docs/PROVIDERS.md), [initial verification](docs/VERIFICATION.md), and [session discovery verification](docs/SESSION-DISCOVERY-VERIFICATION.md).
