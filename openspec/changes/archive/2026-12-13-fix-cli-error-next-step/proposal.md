# Proposal

## Why

The Structured agent results requirement says every agent command prints a JSON object with a `status` and a `next_step`, and the README repeats it. When an agent command fails, the CLI prints `{"status":"error","error":"…"}` with no `next_step`, for example for `wait <change> --timeout=-1`, `reply <change> --status invalid` or `feedback <change> --batch 0`. An agent following `next_step` gets no guidance at exactly the moment it needs it.

## What changes

- The JSON error result adds the fixed `next_step` "Fix the error and check whether the command already took effect before retrying." It covers every command that changes state and does not repeat the error text.
- Exit code 1, the `error` message, stderr, successful results, Markdown output and commands that print no JSON stay unchanged.

## Capabilities

### Modified capabilities

- `workflow-handoff` gains a Structured agent results scenario for failed commands.

## Impact

`bin/spectater.js` only. No status, exit code, stored state, hook or browser change. Not breaking.
