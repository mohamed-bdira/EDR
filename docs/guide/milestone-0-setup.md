# Milestone 0: setup and a "hello" eBPF program

**Done when:** the VM prints a line each time a program starts.

You will build an Ubuntu VM on your Windows PC, set up the project in it, and write a small sensor. It reports only a PID and a program name. Parent PID, user, path and arguments come in milestone 1.

## How to use this guide

- Do the steps in order. Each ends with a question: answer it in the chat, in your own words.
- Every command says where it runs. **[Windows]** means PowerShell on your PC. **[VM]** means a terminal in the VM.
- If your output differs from "You should see", stop and send me the output.

### What was tested, and what was not

| Part | Status |
| --- | --- |
| All project code, `make` targets, unit tests, build from a fresh clone | Run on Ubuntu 24.04, amd64, Go 1.27.5, clang 18 |
| Loading the sensor and seeing live events | Run as root in a cloud sandbox, kernel 6.18. **Not** run on your VM's kernel; step 11 does that |
| VirtualBox, the Ubuntu installer, PowerShell and VS Code (steps 1 to 4) | **Not run.** I have no Windows PC. Button names may differ slightly |
| Installing Go (step 5) and the GitHub steps (6 and 12) | **Not run.** CI runs for the first time when you push |

### The idea in one minute

- **eBPF** lets you run a small program inside the kernel. Before it runs, the kernel's **verifier** checks that it cannot crash or loop forever. This makes it much safer than a kernel module.
- A **tracepoint** is a named place in the kernel where such a program can be attached. We use `sched_process_exec`, which is reached each time a program starts successfully.
- A **ring buffer** is memory shared between the kernel and our agent. The kernel side writes events, and the Go side reads them.

```text
program starts -> tracepoint -> hello.bpf.c -> ring buffer -> main.go -> terminal
                  '------------- kernel ----------------'    '---- user space ----'
```

---

## Step 1. Create the virtual machine

**What and why.** The agent runs as root and loads code into the kernel. In a VM, a mistake costs you a snapshot restore instead of your PC.

1. Download VirtualBox for **Windows hosts** from <https://www.virtualbox.org/wiki/Downloads> and install it with the default options.
2. Download `ubuntu-24.04.5-live-server-amd64.iso` from <https://releases.ubuntu.com/24.04/>. The Server version has no desktop, so it is light. You will edit from Windows.
3. **[Windows]** Check that the download is intact:

   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\ubuntu-24.04.5-live-server-amd64.iso" -Algorithm SHA256
   ```

   You should see this hash (PowerShell prints it in capitals, which is fine):

   ```text
   97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8
   ```

   Without this check, you could install from a corrupted or altered file and not know. If Ubuntu has published a newer 24.04 image, use it and compare with the `SHA256SUMS` file on the same page.

4. In VirtualBox, click **New** and enter:

   | Setting | Value | Why |
   | --- | --- | --- |
   | Name | `edr-lab` | |
   | ISO image | the file you downloaded | |
   | Unattended installation | **off** (skip it) | You choose the options yourself in step 2 |
   | Memory | 4096 MB | Compiling needs some room |
   | CPUs | 2 | |
   | Disk | 25 GB | Grows only as it is used |

5. Open the VM's **Settings > Network**. Adapter 1 should be **NAT**. Open **Port Forwarding** (it may be under Advanced) and add a rule:

   | Name | Protocol | Host IP | Host port | Guest IP | Guest port |
   | --- | --- | --- | --- | --- | --- |
   | ssh | TCP | 127.0.0.1 | 2222 | (empty) | 22 |

   With NAT, the VM can reach the internet but nothing can reach the VM. This rule opens one door: port 2222 on your PC leads to SSH in the VM. The host IP `127.0.0.1` means only your own PC can use it. If you left it empty, other machines on your network could try to log in.

**Question 1.** Why is a VM a safer place than your own PC to run this agent, when both would run the same code?

---

## Step 2. Install Ubuntu

**What and why.** We need Linux 5.8 or newer for the ring buffer. Ubuntu 24.04 has 6.8 or newer.

Start the VM, choose **Try or Install Ubuntu Server**, and accept the defaults except here:

| Screen | Choose | Why |
| --- | --- | --- |
| Type of installation | Ubuntu Server (not minimized) | Minimized leaves out common tools |
| Storage | Use an entire disk, and **untick** "Set up this disk as an LVM group" | With LVM, the installer may give Ubuntu only part of the disk |
| Profile | A username and password you will remember | This guide calls the username `YOURUSER` |
| SSH | **Tick** "Install OpenSSH server" | Without it, you cannot connect from Windows |
| Featured snaps | None | |

When it finishes, choose **Reboot Now**. If it asks you to remove the installation medium, press Enter. Log in once in the VirtualBox window.

**[VM]** Install the updates and restart:

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo reboot
```

`apt-get update` refreshes the list of packages. `upgrade` installs newer versions. The restart makes the VM use the new kernel if there was one.

**Question 2.** What does `sudo` do, and why does installing updates need it?

---

## Step 3. Connect from Windows with SSH and VS Code

**What and why.** You edit in VS Code on Windows, but the files and commands live in the VM. An SSH key replaces the password: Windows keeps the private half, the VM gets the public half.

1. **[Windows]** Create a key if you do not have one:

   ```powershell
   if (!(Test-Path "$env:USERPROFILE\.ssh\id_ed25519")) { ssh-keygen -t ed25519 }
   ```

   Press Enter to accept the file location. A passphrase is recommended.

2. **[Windows]** Copy the public half to the VM. Replace `YOURUSER`:

   ```powershell
   type "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh -p 2222 YOURUSER@127.0.0.1 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
   ```

   The first time, SSH shows a fingerprint. Type `yes`, then your VM password. The `chmod` commands let only you read the files. SSH ignores the key if other users can change them.

3. **[Windows]** Give the VM a short name. Replace `YOURUSER` before running:

   ```powershell
   Add-Content -Encoding ascii "$env:USERPROFILE\.ssh\config" @"

   Host edr-lab
       HostName 127.0.0.1
       Port 2222
       User YOURUSER
   "@
   ```

   The closing `"@` must be at the very start of its line, or PowerShell keeps waiting for more text.

4. **[Windows]** Test it:

   ```powershell
   ssh edr-lab
   ```

   You should get the VM's prompt without typing the VM password. Type `exit` to leave.

5. Install VS Code from <https://code.visualstudio.com/>. In **Extensions**, install **Remote - SSH** by Microsoft.
6. Press `F1`, choose **Remote-SSH: Connect to Host**, then `edr-lab`. If asked for the platform, choose **Linux**.

You should see `SSH: edr-lab` in the bottom left corner. From now on, **[VM]** means the terminal in this window: **Terminal > New Terminal**.

**Question 3.** Which half of the key is in the VM, and why is it not a disaster if someone reads it?

---

## Step 4. Check the kernel and take a snapshot

**What and why.** Two quick checks tell you whether eBPF will work, before you write any code.

**[VM]**

```bash
uname -rm
ls -lh /sys/kernel/btf/vmlinux
```

You should see version 6.8 or newer with `x86_64`, and a file of a few megabytes.

- `uname -rm` prints the kernel version and the CPU type.
- `/sys/kernel/btf/vmlinux` is **BTF**: a description of the kernel's own data types. CO-RE uses it to adapt one build to different kernels. The hello program reads no kernel structures, so it does not need CO-RE yet. Milestone 1 will.

Now take the snapshot. **[VM]**

```bash
sudo poweroff
```

In VirtualBox, select the VM, open **Snapshots**, click **Take**, and name it `clean-install`. Start the VM again and reconnect VS Code.

A snapshot saves the whole disk. If something breaks, restore it and you are back here. Your safety rules ask for one before any attack simulation.

**Question 4.** What does a snapshot protect you from that a Git commit does not?

---

## Step 5. Install the tools

**[VM]**

```bash
sudo apt-get install -y git make curl clang llvm libbpf-dev linux-libc-dev
```

| Package | What it does here | Without it |
| --- | --- | --- |
| `git`, `make`, `curl` | Version control, short commands, downloads | |
| `clang` | Compiles C into eBPF instructions | Nothing to load into the kernel |
| `llvm` | Provides `llvm-strip`, which removes unneeded debug data | `bpf2go` fails |
| `libbpf-dev` | Provides `bpf/bpf_helpers.h` | `'bpf/bpf_helpers.h' file not found` |
| `linux-libc-dev` | Provides `linux/bpf.h` | `'linux/bpf.h' file not found` |

Now install Go. Ubuntu's own Go package is too old: `cilium/ebpf` v0.22.0 needs Go 1.25 or newer. **[VM]**

```bash
cd /tmp
curl -fLO https://go.dev/dl/go1.27.5.linux-amd64.tar.gz
sha256sum go1.27.5.linux-amd64.tar.gz
```

You should see this hash, which is the one published on <https://go.dev/dl/>. If it differs, delete the file and download it again:

```text
174b28eaedab04ef98bf14ee72d24122d14f66fcde618c76028b61d9f88fff91
```

**[VM]**

```bash
sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.profile
source ~/.profile
go version
clang --version | head -1
```

You should see `go version go1.27.5 linux/amd64` and `Ubuntu clang version 18` with some more digits.

- `tar -C /usr/local` unpacks Go into `/usr/local/go`.
- `PATH` is the list of folders the shell searches for commands. Without that line, you get `go: command not found`.
- `~/.profile` is read when you log in. If a **new** VS Code terminal cannot find `go`, press `F1`, run **Remote-SSH: Kill VS Code Server on Host**, and reconnect.

**Question 5.** Why do we need two compilers, clang and Go?

---

## Step 6. Connect to GitHub and clone the project

**What and why.** The VM needs its own key to push to GitHub. A separate key means you can revoke the VM without affecting your PC.

1. **[VM]** Create the key and print its public half:

   ```bash
   ssh-keygen -t ed25519 -C edr-lab
   cat ~/.ssh/id_ed25519.pub
   ```

2. Copy the printed line. On GitHub, open **Settings > SSH and GPG keys > New SSH key**, paste it and save.

3. **[VM]** Test it:

   ```bash
   ssh -T git@github.com
   ```

   Type `yes` if asked. You should see `Hi mohamed-bdira! You've successfully authenticated...`

4. **[VM]** Tell Git who you are. Your repository is public, and so is the email in every commit. On GitHub, open **Settings > Emails**, turn on **Keep my email addresses private**, and copy the `noreply` address shown there:

   ```bash
   git config --global user.name "Mohamed Bdira"
   git config --global user.email "PASTE_YOUR_NOREPLY_ADDRESS"
   ```

5. **[VM]** Clone, and create your `main` branch from the one that holds the documents:

   ```bash
   cd ~
   git clone git@github.com:mohamed-bdira/ERD.git
   cd ERD
   git switch --no-track -c main origin/mo/friendly-tesla-hvu5fn
   git push -u origin main
   ls
   ```

   You should see `CLAUDE.md  docs`.

6. On GitHub, open the repository's **Settings > General > Default branch**. If it is not `main`, switch it to `main`.

I write documents on `mo/friendly-tesla-hvu5fn`, and you work on `main`. When I say that a document is new or changed, bring it in with **[VM]**:

```bash
git fetch origin
git merge --no-edit origin/mo/friendly-tesla-hvu5fn
```

7. In VS Code, choose **File > Open Folder** and open `/home/YOURUSER/ERD`.

**Question 6.** What is the difference between `git fetch` and `git merge`?

---

## Step 7. Start the Go project

All commands from here run in `~/ERD`.

### 7a. Create `.gitignore`

In VS Code, create a file named `.gitignore` in the `ERD` folder:

```gitignore
# Compiled agent
/bin/

# Files written by bpf2go. "make generate" recreates them.
/cmd/edr/hello_bpfe[lb].go
/cmd/edr/hello_bpfe[lb].o

# Logs can contain passwords from command lines. Never commit them.
*.log
*.jsonl
```

- `/bin/` holds the compiled agent. Anyone can rebuild it.
- `bpf2go` writes the `hello_bpfe...` files in step 9. `[lb]` matches one letter, `l` or `b`. We do not commit them, so CI proves the project builds from its source.
- The log lines apply your safety rule early. There are no logs yet, but the repository is public and command lines can contain passwords.

### 7b. Create the module and add the library

**[VM]**

```bash
go mod init github.com/mohamed-bdira/ERD
go get github.com/cilium/ebpf@v0.22.0
go get -tool github.com/cilium/ebpf/cmd/bpf2go@v0.22.0
cat go.mod
```

You should see, at the end:

```text
module github.com/mohamed-bdira/ERD

go 1.27.5

require (
	github.com/cilium/ebpf v0.22.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
)

tool github.com/cilium/ebpf/cmd/bpf2go
```

- A **module** is a Go project. `go.mod` holds its name and the exact version of each library.
- `go get` adds a library. `go.sum`, a new file, holds checksums so a library cannot change without you noticing. Commit both.
- `-tool` records `bpf2go` as a tool of this project, so you, CI and anyone else use the same version.
- `// indirect` means that no code imports it yet. Step 9 fixes that.

### 7c. Commit

**[VM]**

```bash
git add .gitignore go.mod go.sum
git commit -m "Start Go module"
```

**Question 7.** What could go wrong if `go.mod` did not fix the library's version?

---

## Step 8. Write the kernel side

Create the folder `bpf` and, in it, the file `bpf/hello.bpf.c`:

```c
// hello.bpf.c: runs inside the kernel and reports each program that starts.

#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

#define COMM_LEN 16

// One message from the kernel to the Go agent.
struct event {
	__u32 pid;
	__u8 comm[COMM_LEN];
};

// The ring buffer that carries events to the agent.
struct {
	__uint(type, BPF_MAP_TYPE_RINGBUF);
	__uint(max_entries, 256 * 1024);
	__type(value, struct event);
} events SEC(".maps");

SEC("tracepoint/sched/sched_process_exec")
int handle_exec(void *ctx)
{
	struct event *e;

	e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
	if (!e)
		return 0;

	e->pid = bpf_get_current_pid_tgid() >> 32;
	bpf_get_current_comm(e->comm, sizeof(e->comm));

	bpf_ringbuf_submit(e, 0);
	return 0;
}

char LICENSE[] SEC("license") = "Dual MIT/GPL";
```

**Line by line**

| Code | What it does | Without it |
| --- | --- | --- |
| `#include <linux/bpf.h>` | Kernel constants and types, such as `__u32` and `BPF_MAP_TYPE_RINGBUF` | Does not compile |
| `#include <bpf/bpf_helpers.h>` | `SEC`, `__uint` and the `bpf_...` helper functions | Does not compile |
| `struct event` | The message format: 4 bytes of PID and 16 of name. 16 is the kernel's own limit for this short name, called `comm` | The two sides could not agree on the bytes |
| `events ... SEC(".maps")` | Declares a **map**, which is memory shared by the kernel and user space. This one is a 256 KiB ring buffer | Nowhere to put events |
| `__type(value, struct event)` | Keeps the struct's description in the compiled file, so `bpf2go` can write the same struct in Go | `bpf2go` stops with `looking up type event: not found` |
| `SEC("tracepoint/...")` | Puts the function in a named section. The loader reads the name to know the program's type | The loader does not know what the function is |
| `void *ctx` | The tracepoint's own data. Not used yet | |
| `bpf_ringbuf_reserve` | Asks for space for one event | |
| `if (!e) return 0;` | The buffer may be full, and then `e` is null. We lose that event | **The verifier refuses the program** with `invalid mem access 'ringbuf_mem_or_null'` |
| `bpf_get_current_pid_tgid() >> 32` | Returns two numbers in 64 bits. The upper half is what users call the PID. The lower half is the thread ID | You would print thread IDs |
| `bpf_get_current_comm` | Copies the program's short name. At this tracepoint, it is already the new program's name | |
| `bpf_ringbuf_submit` | Hands the event to the reader | **The verifier refuses the program**, because reserved space must be submitted or discarded |
| `LICENSE` | Some kernel helpers are only for GPL-compatible programs | Later milestones could not use those helpers |

Our `struct` has no padding: 4 + 16 = 20 bytes. In milestone 1, field order will matter more.

**[VM]** Check that it compiles, before adding any Go:

```bash
clang -O2 -g -Wall -Werror -target bpf -I/usr/include/x86_64-linux-gnu -c bpf/hello.bpf.c -o /tmp/hello.o
file /tmp/hello.o
```

You should see `ELF 64-bit LSB relocatable, eBPF, version 1 (SYSV), with debug_info, not stripped`.

- `-target bpf` produces eBPF instructions, not instructions for your CPU.
- `-O2` is needed in practice: the verifier often rejects unoptimized eBPF code.
- `-g` adds the type information (BTF) that `bpf2go` reads.
- `-Wall -Werror` turns warnings into errors.
- `-I/usr/include/x86_64-linux-gnu` is where Ubuntu keeps `asm/types.h`. Without it, you get `'asm/types.h' file not found`. This path is for Intel and AMD CPUs only.

**[VM]**

```bash
git add bpf/hello.bpf.c
git commit -m "Add hello eBPF program"
```

**Question 8.** Remove the `if (!e) return 0;` lines in your head. The code still compiles. Who refuses it, when, and why?

---

## Step 9. Write the Go side

Create the folder `cmd/edr` and, in it, the file `cmd/edr/main.go`:

```go
// Command edr loads the eBPF sensor and prints a line for each program that starts.
package main

import (
	"bytes"
	"encoding/binary"
	"errors"
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"

	"github.com/cilium/ebpf/link"
	"github.com/cilium/ebpf/ringbuf"
)

//go:generate go tool bpf2go -tags linux -type event hello ../../bpf/hello.bpf.c -- -O2 -g -Wall -Werror -I/usr/include/x86_64-linux-gnu

func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}

func run() error {
	// 1. Load the compiled eBPF program and its map into the kernel.
	var objs helloObjects
	if err := loadHelloObjects(&objs, nil); err != nil {
		return fmt.Errorf("load eBPF objects (are you root?): %w", err)
	}
	defer objs.Close()

	// 2. Attach the program to the tracepoint, so it runs on every exec.
	tp, err := link.Tracepoint("sched", "sched_process_exec", objs.HandleExec, nil)
	if err != nil {
		return fmt.Errorf("attach tracepoint: %w", err)
	}
	defer tp.Close()

	// 3. Open the ring buffer for reading.
	rd, err := ringbuf.NewReader(objs.Events)
	if err != nil {
		return fmt.Errorf("open ring buffer: %w", err)
	}
	defer rd.Close()

	// 4. On Ctrl+C or a stop request, close the reader. That ends the loop below.
	stop := make(chan os.Signal, 1)
	signal.Notify(stop, os.Interrupt, syscall.SIGTERM)
	go func() {
		<-stop
		rd.Close()
	}()

	fmt.Println("Watching for new programs. Press Ctrl+C to stop.")

	// 5. Wait for events and print them.
	for {
		record, err := rd.Read()
		if errors.Is(err, ringbuf.ErrClosed) {
			fmt.Println("Stopped.")
			return nil
		}
		if err != nil {
			return fmt.Errorf("read ring buffer: %w", err)
		}

		e, err := decodeEvent(record.RawSample)
		if err != nil {
			log.Printf("skipping event: %v", err)
			continue
		}
		fmt.Printf("exec pid=%d name=%s\n", e.Pid, commString(e.Comm))
	}
}

// decodeEvent turns the raw bytes sent by the kernel into a Go struct.
func decodeEvent(raw []byte) (helloEvent, error) {
	var e helloEvent
	if err := binary.Read(bytes.NewReader(raw), binary.NativeEndian, &e); err != nil {
		return helloEvent{}, fmt.Errorf("decode event: %w", err)
	}
	return e, nil
}

// commString returns the program name without the zero bytes that pad it to 16.
func commString(comm [16]uint8) string {
	name, _, _ := bytes.Cut(comm[:], []byte{0})
	return string(name)
}
```

**The `//go:generate` line.** It is a comment that `go generate` runs as a command. There must be no space after `//`. It runs `bpf2go`, which compiles `hello.bpf.c` and writes Go code to load it.

| Part | Meaning |
| --- | --- |
| `go tool bpf2go` | The version fixed in `go.mod` |
| `-tags linux` | The generated code is built only on Linux |
| `-type event` | Also write the C `struct event` as a Go type, `helloEvent` |
| `hello` | The start of every generated name: `helloObjects`, `loadHelloObjects`, `helloEvent` |
| `../../bpf/hello.bpf.c` | The path from `cmd/edr` to the C file |
| after `--` | The same clang options as in step 8. `bpf2go` adds the target itself |

**Go ideas used here**

- `if err := f(); err != nil { ... }`: Go functions return errors as values, and you check each one. `%w` wraps an error, adding context and keeping the original.
- `defer objs.Close()`: runs when the function returns, whatever the reason.
- `main` only calls `run`, because `log.Fatal` ends the program at once and **skips every `defer`**. Returning an error from `run` lets the cleanup happen first.
- `go func() { ... }()`: starts a **goroutine**, a function that runs at the same time as the rest.
- `chan os.Signal`: a **channel**, a pipe between goroutines. `<-stop` waits until something arrives.

**The numbered parts**

1. **Load.** `loadHelloObjects` sends the program and the map to the kernel. The verifier runs here. `defer` releases them at the end.
2. **Attach.** Loading alone does nothing. `link.Tracepoint` connects the program to `sched_process_exec`. `HandleExec` is `handle_exec` from the C file. Closing the link detaches it.
3. **Open the ring buffer.** `Events` is the `events` map from the C file.
4. **Stop cleanly.** `rd.Read()` waits, so the main loop cannot also watch for Ctrl+C. The goroutine waits for the signal and closes the reader. `Read` then returns `ErrClosed` and the loop ends.
5. **Read and print.** `continue` skips one bad event and keeps the agent alive.

**The two small functions**

- `decodeEvent` copies raw bytes into the struct. `NativeEndian` means "the byte order of this CPU", which is right because kernel and agent share the same machine. It is separate from the loop so that a test can call it without root.
- `commString` cuts at the first zero byte. The kernel fills the 16 bytes with zeros after the name. Without the cut, invisible zero bytes would reach your terminal, and later break comparisons such as `name == "curl"`.

Now generate and build. **[VM]**

```bash
go generate ./...
go mod tidy
go build -o bin/edr ./cmd/edr
ls cmd/edr bin
```

You should see `edr` in `bin`, and in `cmd/edr`: `hello_bpfeb.go  hello_bpfeb.o  hello_bpfel.go  hello_bpfel.o  main.go`.

- `el` and `eb` mean little-endian and big-endian CPUs. Your PC uses `el`.
- `go mod tidy` makes `go.mod` match what the code imports. The `// indirect` after `cilium/ebpf` disappears.
- The order matters. Without `go generate`, the build says `undefined: helloObjects`.
- The `.o` file is placed inside the final program. That is why you can copy one file to another machine and run it.

Open `cmd/edr/hello_bpfel.go` and find `type helloEvent struct`. It has your two fields, plus `structs.HostLayout`, which asks Go to lay out the struct as C does.

**[VM]**

```bash
git add cmd/edr/main.go go.mod go.sum
git commit -m "Load the eBPF program and print exec events"
```

**Question 9.** Why does `main` call `run` instead of holding all the code itself?

---

## Step 10. Add a unit test and the Makefile

### 10a. Create `cmd/edr/main_test.go`

```go
package main

import (
	"encoding/binary"
	"testing"
)

func TestDecodeEvent(t *testing.T) {
	// Build the same 20 bytes the kernel would send: a 4-byte PID, then a 16-byte name.
	raw := make([]byte, 20)
	binary.NativeEndian.PutUint32(raw[0:4], 4242)
	copy(raw[4:], "curl")

	e, err := decodeEvent(raw)
	if err != nil {
		t.Fatalf("decodeEvent returned an error: %v", err)
	}
	if e.Pid != 4242 {
		t.Errorf("Pid = %d, want 4242", e.Pid)
	}
	if got := commString(e.Comm); got != "curl" {
		t.Errorf("name = %q, want %q", got, "curl")
	}
}

func TestDecodeEventTooShort(t *testing.T) {
	if _, err := decodeEvent([]byte{1, 2, 3}); err == nil {
		t.Error("decodeEvent accepted 3 bytes, want an error")
	}
}
```

- Go finds tests by name: files ending in `_test.go`, functions starting with `Test`.
- The first test builds the bytes by hand, so it needs neither root nor eBPF. It protects the agreement between C and Go. If you change `struct event` and forget this side, it is likely to fail.
- The second checks that bad input gives an error, not a wrong event.
- `t.Fatalf` stops the test. `t.Errorf` reports a problem and continues.

**[VM]**

```bash
go test -v ./...
```

You should see two `--- PASS` lines, then `ok  	github.com/mohamed-bdira/ERD/cmd/edr`.

### 10b. Create `Makefile`

Create a file named `Makefile`, with no extension, in the `ERD` folder. **The indented lines must start with a Tab, not spaces.**

```makefile
.PHONY: all generate build test check run

all: build

# Compile the eBPF C code and write the Go code that loads it.
generate:
	go generate ./...

# Build the agent into bin/edr.
build: generate
	go build -o bin/edr ./cmd/edr

# Run the unit tests. No root needed.
test: generate
	go test ./...

# Fail if a file is badly formatted or go vet finds a likely mistake.
check: generate
	@test -z "$$(gofmt -l .)" || { echo "Run gofmt -w on:"; gofmt -l .; exit 1; }
	go vet ./...

# Build as you, then run as root. Only do this inside the VM.
run: build
	sudo ./bin/edr
```

**[VM]** Check the tabs:

```bash
grep -c "$(printf '\t')" Makefile
```

You should see `6`. If not, VS Code changed tabs into spaces: press `F1`, run **Convert Indentation to Tabs**, and save. With spaces, `make` says `*** missing separator.  Stop.`

- `build: generate` means "do `generate` first". So you never build with old kernel code.
- `.PHONY` says that these are command names, not files. Without it, a file called `test` would make `make test` do nothing.
- In a Makefile, `$` must be written `$$` to reach the shell. The `@` hides the command itself.
- `gofmt -l .` lists badly formatted files. `go vet` finds likely mistakes that still compile.
- Only `run` uses `sudo`. Building as root would leave files that you cannot edit.

`make vm-test` from the brief is not here: there are no sensors or simulations to test yet.

**[VM]**

```bash
make check
make test
make
```

You should see no errors. If `make check` prints `Run gofmt -w on:`, run `gofmt -w cmd` and try again. **[VM]**

```bash
git add cmd/edr/main_test.go Makefile
git commit -m "Add decode test and Makefile"
```

**Question 10.** The unit tests pass without root. Name one thing that could still be broken in the real agent.

---

## Step 11. See it work

This is the step that I could not run on your kernel.

1. **[VM, terminal 1]**

   ```bash
   cd ~/ERD
   make run
   ```

   You should see `Watching for new programs. Press Ctrl+C to stop.`

2. **[VM, terminal 2]** Open a second terminal with the `+` button:

   ```bash
   ls
   date
   /bin/echo hello
   echo hello
   ```

   In terminal 1, you should see lines like these. Your PIDs will differ:

   ```text
   exec pid=7711 name=ls
   exec pid=7712 name=date
   exec pid=7922 name=echo
   ```

   There are **four** commands but **three** lines. That is correct, and it is the question below. You may also see other names, such as `sh`, `ps` or `sleep`. VS Code and Ubuntu start programs in the background.

3. Press **Ctrl+C** in terminal 1. You should see `Stopped.`

4. **[VM]** See what happens without root:

   ```bash
   ./bin/edr
   ```

   You should see an error that starts with `load eBPF objects (are you root?)`. The kernel lets only privileged users load this. The message may also mention `MEMLOCK`: ignore that, the cause is the missing root.

**If it fails with `sudo`**

| Message | Cause |
| --- | --- |
| `operation not permitted` | Secure Boot may be on. Shut down the VM and turn it off in **Settings > System** |
| `attach tracepoint: ...` | Run `sudo ls /sys/kernel/tracing/events/sched/sched_process_exec` and send me the output |
| Anything else | Send me the full message and the output of `uname -r` |

**Question 11.** Why did `/bin/echo hello` appear, but not `echo hello`? And what does this mean for someone relying on this sensor to see everything an attacker does in a shell?

---

## Step 12. Add CI and push

**What and why.** CI (continuous integration) builds and tests every push on a clean GitHub machine. It catches "works only on my VM".

Create the folders `.github/workflows` and, in them, the file `.github/workflows/ci.yml`. In YAML, indentation is part of the meaning, so copy it exactly, with spaces:

```yaml
name: CI

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod

      - name: Install eBPF build tools
        run: |
          sudo apt-get update
          sudo apt-get install -y clang llvm libbpf-dev linux-libc-dev

      - name: Check formatting and vet
        run: make check

      - name: Unit tests
        run: make test

      - name: Build
        run: make build
```

- `on: push` and `pull_request`: when to run.
- `permissions: contents: read`: the job can read the code and nothing more. If a tool in the job were malicious, it could not change your repository.
- `runs-on: ubuntu-24.04`: the same system as your VM.
- `uses:` runs a ready-made action. `checkout` downloads your code. `setup-go` installs the Go version written in `go.mod`.
- The last three steps are the same `make` commands that you use. If CI fails, you can reproduce it in the VM.

CI does not load the sensor. That test stays in your VM, as the brief says.

**[VM]**

```bash
git add .github/workflows/ci.yml
git commit -m "Add CI"
git status
git push
```

`git status` should say `nothing to commit, working tree clean`. If it lists a `hello_bpfe...` file, check `.gitignore` against step 7a.

On GitHub, open the **Actions** tab. After a few minutes, you should see a green check mark. If it is red, open the failed step and send me the message.

**Question 12.** CI is green. Does that prove that the sensor works? Why?

---

## Final check

- [ ] `make run` prints a line each time a program starts
- [ ] Ctrl+C prints `Stopped.`
- [ ] `make check` and `make test` pass
- [ ] CI is green on `main`
- [ ] You can explain this path aloud: tracepoint, eBPF program, ring buffer, Go agent

Then shut down the VM and take a second snapshot, `milestone-0-done`.

Tell me **"milestone 0 is done, check my work"** and send your answers. I will read your files on `main`, run the tests and point out mistakes. The guide for milestone 1 comes after that.
