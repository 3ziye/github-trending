# go-linux

[![PkgGoDev](https://pkg.go.dev/badge/github.com/goccy/go-linux)](https://pkg.go.dev/github.com/goccy/go-linux)
[![CI](https://github.com/goccy/go-linux/actions/workflows/ci.yml/badge.svg)](https://github.com/goccy/go-linux/actions/workflows/ci.yml)

A Linux machine inside a Go process: a real Linux kernel, translated to
Go, that boots in 23 milliseconds on memory of its own and reaches
nothing of the host but what its `Config` gives it. No daemon, no root,
no hypervisor, no cgo.

The kernel is [unkernel](https://github.com/pithings/unkernel)'s (Linux
with an emulated 64-bit ARM processor, as WebAssembly), translated to Go
by [wasm2go](https://github.com/goccy/wasm2go). Programs of the guest
are ordinary Linux programs for arm64.

## Features

- **A real Linux kernel in your process.** A library call starts a
  machine: pure Go, no cgo, no daemon, no root, no KVM or hypervisor, on
  macOS and on Linux. Each machine has its own kernel, processes, file
  systems and network stack.
- **Any container as one pure-Go binary.** An OCI image, written to one
  file by `golinux save` and embedded with `//go:embed`, runs from the
  program's own binary (`oci.Read`): the kernel and the container ship
  as a single file built with `CGO_ENABLED=0`, and nothing is installed
  or downloaded where it runs.
- **Secure by default.** A machine's zero `Config` reaches nothing of the
  host. Every file system, network destination, host program and limit
  is granted from Go: network rules are judged on the host for each
  connection, a name resolves only when a rule allows it, a host
  directory cannot be left through `..` or a symbolic link, and the
  guest's memory is confined to a guarded reservation of its own.
- **Fast to start.** 23 ms from `linux.New` to the result of the first
  program, 50 ms on an OCI image; a snapshot of a running machine
  restores in 2 to 3 ms, and a PostgreSQL restored from one takes
  connections 46 ms later.
- **JIT.** Two opt-in JITs compile the guest's code to native code on
  arm64 hosts: `BasicBlockJIT` translates each basic block once it has
  run a few times (a shell loop 12.8 times as fast, `sha256sum` 12
  times), and `RegionJIT` compiles regions of hot code through
  WebAssembly (2.1 and 6 times). Both prove each piece of code they
  make on its machine code, to keep its memory accesses in the guest's
  memory and its branches in its code, before it runs.
- **Docker compatible.** OCI images from any registry or from `docker
  save`, a docker-like API in Go, a `golinux run` command, and the Docker
  Engine API served in your own process, so the `docker` command and
  libraries like testcontainers-go run their containers as machines.
- **Networks by name.** Machines on a `linux.Network`, and servers of
  your own process, reach each other by name as docker compose services
  do; `Publish` makes a guest port a host port.
- **Go functions as Linux programs.** A `linux.Program` is a Go function
  of the host that runs as a process of the guest, at the host's speed.
- **Files and snapshots from Go.** The machine's files as an `io/fs.FS`
  that can also write, tar archives in and out, and snapshots of a
  running machine, every process included.

## Compared with other ways to run containers

| | go-linux | Docker | gVisor | Firecracker |
| --- | --- | --- | --- | --- |
| What runs it | a library, in your Go process | a daemon (dockerd, containerd) | an OCI runtime (`runsc`) under Docker or containerd | a virtual machine monitor, one process per microVM |
| What the host needs | nothing but the program: no cgo, root, daemon or KVM | the daemon, root or a rootless setup | Linux; ptrace, seccomp or KVM | Linux with KVM |
| Host systems | macOS, Linux, and Windows in part (see Requirements); amd64 and arm64 | Linux (macOS and Windows through a Linux VM) | Linux | Linux |
| Kernel of the workload | its own Linux, in the process | the host's | gVisor's own, a reimplementation of Linux's system calls in user space | its own Linux, in a VM |
| Isolation | a machine of its own; nothing of the host but what the `Config` grants | namespaces, cgroups, seccomp | system calls answered by a user-space kernel | hardware virtualization |
| Workload's processor | emulated arm64, on any host's processor (JIT opt-in on arm64 Linux and macOS hosts) | native | native | native |
| Images | OCI, linux/arm64 | OCI | OCI | a root file system image |
| One self-contained binary | yes, with the image embedded | no | no | no |

The price of go-linux is speed: the guest's processor is emulated, so
programs compute many times slower than on the host (see Speed).
Starting is fast; computing is not.

## Synopsis

```go
package main

import (
	"context"
	"fmt"
	"log"

	linux "github.com/goccy/go-linux"
	"github.com/goccy/go-linux/oci"
)

func main() {
	ctx := context.Background()

	// A machine with nothing of the host.
	vm, err := linux.New(linux.Config{})
	if err != nil {
		log.Fatal(err)
	}
	defer vm.Close()
	re