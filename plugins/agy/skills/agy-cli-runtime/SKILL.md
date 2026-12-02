---
name: agy-cli-runtime
description: Internal helper contract for calling the agy-companion runtime from Claude Code
user-invocable: false
---

# agy Runtime

Use this skill only inside the `agy:agy-rescue` subagent.

Primary helper:
- `bash "${CLAUDE_PLUGIN_ROOT}/scripts/agy-companion.sh" task [--resume] [--read-only] [--model <id>] [--effort <level>] "<task text>"`

Execution rules:
- The rescue subagent is a forwarder, not an orchestrator. Its only job is to invoke `task` once and return that stdout unchanged.
- Prefer the helper over hand-rolled direct `agy` strings or any other Bash activity.
- Do not call `setup` or `review` from `agy:agy-rescue`.
- Use exactly one `task` invocation per rescue handoff.
- Quote the task text as one argument.

Flag mapping:
- `--background` and `--wait`: Claude-side execution control only. Strip before calling `task`.
- `--resume`: pass `--resume`; the script maps it to `agy --continue`.
- `--resume` resumes the most recent agy conversation globally, not per repo. It may not be the conversation from this repository.
- `--fresh`: pass nothing (no `--continue`). Strip the token.
- `--read-only`: pass through; the script adds `agy --sandbox`, which blocks writes in the repo. agy is write-capable by default. Use it only when the user explicitly wants no edits (review, diagnosis, research only).
- `--model <id>`: pass through.
- `--effort <level>`: pass through. Accepted values are `low`, `medium`, `high`, `xhigh`, `max`.
- Leave `--model` and `--effort` unset unless the user explicitly asks.

Safety rules:
- Preserve the user's task text as-is apart from stripping routing flags.
- Do not inspect the repository or read repository files, grep, summarize output, or do any follow-up work.
- Return successful stdout of the `task` command exactly as-is. On failure, preserve agy's stdout/stderr, including partial output and the wrapper's exit-code diagnostic.
- If Claude Code moves the Bash call to the background, wait for the original job's completion notification. Use Read on its reported output file and forward the result. Do not start another Bash call or return an empty running result.
