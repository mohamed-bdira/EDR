# Mini EDR for Linux: project brief

Project brief for Claude Code. Owner: Mohamed Bdira.

> **Goal.** Build a small endpoint detection and response (EDR) agent that watches a Linux machine through eBPF, detects suspicious behavior with rules, and can stop the process responsible. It is a portfolio project and a way to learn Linux internals, Go and detection engineering.

## 1. How we work together

I am a software engineering graduate now studying cybersecurity. I am new to eBPF and Go. I want to understand and be able to defend this code in an interview, so please follow these rules:

- **Give me the full guide, and I do everything.** At the start of each stage of the plan, write a complete guide in `docs/guide/` with every step in order: commands to run, files to create, all the code, and what I should see.
- **Do not do the steps for me.** Do not create or edit project files, install things or commit. You may write only in `docs/` and `CLAUDE.md`.
- **Leave no gaps.** Say exactly which file each piece of code goes in and where. No "add the rest yourself". Try the code in a temporary folder first when you can.
- **Explain every step:** what it does, why it is done this way, and what would break without it.
- **Check my work when I ask.** Read my files, run the tests and point out mistakes, but let me fix them. End each step with one question to check that I understand.
- **Be honest about testing.** Loading eBPF needs root and a suitable kernel, which a cloud session may not have. If you could not run something, say so and give me the exact command to run in my VM.
- **Protect the scope.** If I ask for something outside the current milestone, add it to `docs/later.md` and remind me what we are finishing.

## 2. What it does

```text
Linux kernel            Go agent (runs as root)
------------            ---------------------------------------
eBPF sensors  --ring--> decode -> process tree -> rule engine
exec/fork/exit  buffer                                |
file, network                            +------------+-----------+
                                         |            |           |
                                     terminal     JSON log    response
                                                      |        (kill)
                                                 alerts page
```

**Example to detect:** a web server starts a shell, and the shell runs `curl` to download a file. Each program is normal alone. The chain is suspicious.

## 3. Technical choices

| Part | Choice | Why |
| --- | --- | --- |
| Kernel side | eBPF in C, with CO-RE and a ring buffer | CO-RE lets one build run on different kernels. The ring buffer needs Linux 5.8 or newer. |
| Agent | Go with `cilium/ebpf` and `bpf2go` | Mature library, a single binary, and easier to start with than Rust. |
| Rules | YAML files, each mapped to MITRE ATT&CK | Easy to read, test and extend. |
| Storage | JSON lines first, SQLite at milestone 7 | No server to run. |
| Alerts page | One simple page served by the agent on localhost | Web skills are not the point of this project. |
| Lab | Ubuntu 24.04 virtual machine with snapshots | Safe to break and restore. |

Check current library versions and documentation before using an API. Propose a change if one of these choices turns out to be wrong, and explain why.

## 4. Safety rules

- Run the agent and every attack simulation **only inside my own VM**, after taking a snapshot.
- Simulations must be harmless: no real malware, and no traffic to machines I do not own.
- Response is **off by default**. It starts in dry-run mode, which only prints what it would kill.
- Never kill PID 1, the agent itself or anything on a protected list. Check the process start time as well as the PID, because Linux reuses PIDs.
- Command lines can contain passwords. Keep logs local, readable only by root, and out of Git.

## 5. Milestones

There are two points where I can stop and still have a complete project to show.

| Step | Build | Done when |
| --- | --- | --- |
| 0. Setup | Repo, VM guide, Makefile, CI, and a "hello" eBPF program | The VM prints a line each time a program starts |
| 1. Exec sensor | Capture time, PID, parent PID, user, program path and arguments | Commands typed in one terminal appear live in another |
| 2. Process tree | Handle fork, exec and exit. Load processes that were already running from `/proc` | Any PID can be shown with its full chain of ancestors |
| 3. Rule engine | Load YAML rules, match events, print alerts. Add the five starter rules | Each rule has one test that fires and one normal case that does not |
| **STOP A: v0.1** | README, architecture diagram, 2-minute demo video, tagged release | **Good enough for my CV** |
| 4. File and network | Sensors for sensitive file access and outbound connections | Events are attached to the right process in the tree |
| 5. Correlation | Rules that link several events in one process chain within a time window | The web server example gives one alert, not three |
| 6. Response | Kill a process, with dry-run and a protected list | A simulated attack is stopped in the VM |
| 7. Alerts page | List of alerts, with the process chain for each one | I can explain an attack from the page alone |
| 8. Evaluation | Selected Atomic Red Team tests, normal-use testing, CPU and memory cost | Results table in the README, including what was missed |
| **STOP B: v1.0** | Technical write-up, with known bypasses | **Strong portfolio piece** |

## 6. Starter rules

These need only process events, so they work at milestone 3. Confirm each ATT&CK ID on attack.mitre.org when writing the rule.

| Rule | ATT&CK technique |
| --- | --- |
| A web server (nginx, apache2) starts a shell, directly or through a child process | T1059.004 Unix Shell |
| A process descended from a web server runs curl or wget | T1105 Ingress Tool Transfer |
| `crontab` is used to edit or install scheduled jobs | T1053.003 Cron |
| `chmod` sets the setuid bit on a file | T1548.001 Setuid and Setgid |
| `insmod` or `modprobe` loads a kernel module | T1547.006 Kernel Modules and Extensions |

### Possible rule format

```yaml
id: web-server-spawns-shell
title: Web server started a shell
severity: high
attack: [T1059.004]
event: exec
match:
  process.name: [sh, bash, dash]
  ancestor.name: [nginx, apache2]
```

## 7. Testing

- **Unit tests, anywhere:** the process tree and rule engine read events through an interface, so tests can replay recorded JSON events without root or eBPF.
- **VM tests, by me:** a `make vm-test` command loads the sensors and runs the harmless simulations.
- **Published results:** detection rate, false positives over a stated period of normal use, dropped events, and CPU and memory overhead. Report only measured numbers.

## 8. Not in this project

Windows or macOS agents, machine learning, user accounts, multiple machines, cloud hosting and a kernel module. Cutting the machine off from the network is an optional extra after v1.0.

## 9. First message to send Claude Code

> Read the attached brief fully. Save it as docs/brief.md and create a short CLAUDE.md with the working rules, safety rules and current milestone. Then ask me up to three questions if anything blocks you. After that, write the full guide for milestone 0 only, including the Ubuntu VM and project setup, with every command and all the code explained. I will do every step myself. Stop there and wait for me.
