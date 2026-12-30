# Mini EDR for Linux

A small eBPF-based EDR agent in Go. Portfolio and learning project; the owner is new to eBPF and Go and must be able to defend every line in an interview. Full brief: `docs/brief.md`.

## Current milestone

**0. Setup**: repo, VM, Makefile, CI, and a "hello" eBPF program.
Done when the VM prints a line each time a program starts.
Do not write the guide for the next milestone until the owner says this one is done.

## Working rules

- The owner does every step. Write only in `docs/` and `CLAUDE.md`. Never create or edit other project files, install things for the project, or commit unless the owner asks.
- Exception agreed by the owner: commit and push `docs/` and `CLAUDE.md` only. Author and committer are the owner's GitHub noreply identity (see `git log`), with no `Co-Authored-By` or session lines, so the owner is the only contributor.
- At the start of each milestone, write one complete guide in `docs/guide/`: every command, every file with its exact path and full code, and the expected output. No gaps.
- Explain every step: what it does, why this way, what would break without it. End each step with one question that checks understanding.
- Try code in a temporary folder first. State plainly what was not run, and give the exact command to run in the VM.
- When asked to check work: read the files, run the tests, point out mistakes. Let the owner fix them.
- Check current library versions and docs before using an API. If a technical choice in the brief proves wrong, propose a change and explain why.
- Requests outside the current milestone go in `docs/later.md`, with a reminder of what is being finished.

## Safety rules

- The agent and all attack simulations run only in the owner's own VM, after a snapshot.
- Simulations are harmless: no real malware, no traffic to machines the owner does not own.
- Response is off by default and starts in dry-run mode.
- Never kill PID 1, the agent itself, or anything on the protected list. Check process start time as well as PID, because PIDs are reused.
- Command lines can contain passwords: logs stay local, readable only by root, and out of Git.
