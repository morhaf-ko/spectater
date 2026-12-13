# Tasks

## 1. Error next step

- [x] 1.1 Add a fixed `next_step` to the JSON `error` result in `bin/spectater.js`, leaving the exit code, `error` message and stderr as they were.
- [x] 1.2 Check with synthetic CLI runs that `wait --timeout=-1`, `reply --status invalid` and `feedback --batch 0` print `next_step`, and that stopped results, Markdown output and commands without JSON are unchanged.

## 2. Gate

- [x] 2.1 Strict OpenSpec validation and `git diff --check` pass.
