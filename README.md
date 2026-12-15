# Mini Kubernetes

[![CI](https://github.com/MITRAKER/mini-kubernetes/actions/workflows/ci.yml/badge.svg)](https://github.com/MITRAKER/mini-kubernetes/actions/workflows/ci.yml)
[![CodeQL](https://github.com/MITRAKER/mini-kubernetes/actions/workflows/codeql.yml/badge.svg)](https://github.com/MITRAKER/mini-kubernetes/actions/workflows/codeql.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/MITRAKER/mini-kubernetes)](https://goreportcard.com/report/github.com/MITRAKER/mini-kubernetes)
[![Go version](https://img.shields.io/github/go-mod/go-version/MITRAKER/mini-kubernetes)](go.mod)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Coding standard: NASA/JPL Power of Ten](https://img.shields.io/badge/coding%20standard-JPL%20Power%20of%20Ten-orange)](CONTRIBUTING.md#coding-standard)

A small container orchestrator written from scratch in Go, to learn how Linux
containers and Kubernetes really work. Every layer is built on raw Linux
primitives (namespaces, cgroups, `pivot_root`), with no Docker or containerd
underneath, and the only third-party dependency is a YAML parser.

> **Learning notes:** [LEARNING.md](LEARNING.md) explains every milestone:
> what was built, why, the concepts behind it, exercises and interview
> questions.

> **Why it's built this way:** [the story behind the build](#the-story-behind-the-build)
> covers the thinking, the tools I chose and the ones I passed on, and what I learned.

## What it can do

- **Run isolated containers** with their own hostname, process tree, filesystem
  and network, and enforce **CPU, memory and process limits** with cgroups
  (v1 and v2).
- **Schedule pods** across nodes by free CPU and memory, spreading the load.
- **Keep Deployments at their replica count**, scale them up and down, and do
  **zero-downtime rolling updates**.
- **Heal itself:** when a node stops sending heartbeats, its pods are recreated
  on healthy nodes.
- **Restart crashed containers** with exponential backoff (`CrashLoopBackOff`)
  and report `OOMKilled` when a container exceeds its memory limit.
- **`minictl`**, a small `kubectl`: `apply -f`, `get`, `logs`, `scale`, `delete`.

## Architecture

```mermaid
flowchart TB
    user(["minictl"]) -->|HTTP| apiserver

    subgraph cp ["Control plane: mkube server"]
        apiserver["API server<br/>REST + validation"] <--> store[("Store<br/>state.json")]
        scheduler["Scheduler<br/>filter + score"] <-->|HTTP| apiserver
        controllers["Controllers<br/>deployments, dead nodes"] <-->|HTTP| apiserver
    end

    subgraph n1 ["node1: mkube agent"]
        a1["Agent"] --> r1["Runtime<br/>namespaces + cgroups"]
        r1 --> c1(["pod"]) & c2(["pod"])
    end
    subgraph n2 ["node2: mkube agent"]
        a2["Agent"] --> r2["Runtime"]
        r2 --> c3(["pod"])
    end

    a1 <-->|"heartbeat, my pods?, status"| apiserver
    a2 <-->|"heartbeat, my pods?, status"| apiserver
    user -.->|logs| a1
```

Every component talks **only to the API server**. Each one runs a
reconciliation loop: read the current state, compare it with the desired
state, take one step to close the gap. Nobody tells the scheduler that a node
died; it just stops seeing that node as Ready.

| Mini Kubernetes | Real Kubernetes |
|---|---|
| `internal/runtime` | runc |
| `mkube agent` | kubelet |
| `internal/apiserver` + store | kube-apiserver + etcd |
| `internal/scheduler` | kube-scheduler |
| `internal/controller` | kube-controller-manager |
| `minictl` | kubectl |

## Demo

Needs Linux, Go 1.23+ and root. One command starts a 3-node cluster on your
machine and walks through scheduling, a node failure, scaling and an OOM kill:

```bash
sudo make demo
```

Output (shortened):

```text
=== Deploying 3 replicas of hello ===
$ minictl get pods
NAME          STATUS    RESTARTS   NODE    AGE
hello-dbjf7   Running   0          node1   3s
hello-n4rpt   Running   0          node2   3s
hello-x2g8h   Running   0          node3   3s

=== Killing node3's agent (simulating a machine failure) ===
$ minictl get nodes
NAME    STATUS     CPU     MEMORY   LAST HEARTBEAT
node1   Ready      1000m   512Mi    1s ago
node2   Ready      1000m   512Mi    1s ago
node3   NotReady   1000m   512Mi    15s ago
$ minictl get pods
NAME          STATUS    RESTARTS   NODE    AGE
hello-dbjf7   Running   0          node1   17s
hello-kkgjg   Running   0          node1   4s      <- replaced automatically
hello-n4rpt   Running   0          node2   17s

=== Memory limits: a pod that uses too much memory ===
memory-hog    OOMKilled   0          node2   4s
```

### Running it by hand

```bash
make build
sudo ./scripts/make-rootfs.sh rootfs          # Alpine minirootfs, ~3 MB
sudo mkdir -p /var/lib/mkube/images
sudo ln -s "$PWD/rootfs" /var/lib/mkube/images/alpine

sudo ./bin/mkube server &                     # control plane on :6443
sudo ./bin/mkube agent -name node1 &          # a node

./bin/minictl apply -f examples/hello.yaml
./bin/minictl get pods
./bin/minictl logs <pod-name>
```

Or run a single container with no cluster at all:

```bash
sudo ./bin/mkube run -name demo -rootfs rootfs -memory 64Mi -cpu 500m -pids 50 -net -- sh
```

### Manifests

```yaml
kind: Deployment
name: hello
replicas: 3
template:
  image: alpine                 # a directory in the node's image folder
  command: ["sh", "-c", "echo hello from $(hostname); sleep 3600"]
  limits: {cpu: 100m, memory: 32Mi}
  restartPolicy: Always         # Always | OnFailure | Never
```

More in [`examples/`](examples).

## Tests and quality

```bash
make check                    # lint (JPL rules), unit tests, tidy modules
sudo make test-integration    # real containers, including a full cluster
sudo make cover               # coverage report, fails below 65%
make vuln                     # known vulnerabilities in dependencies
```

Every pull request runs: **golangci-lint** with 19 linters configured for the
NASA/JPL "Power of Ten" rules (zero findings allowed), **race-detector unit
tests**, **integration tests as root** with real namespaces and cgroups,
a **coverage gate**, **govulncheck** and **CodeQL**. Dependabot keeps
dependencies current, pre-commit hooks run the same checks locally, and
pushing a `v*` tag publishes a release with Linux binaries.
See [CONTRIBUTING.md](CONTRIBUTING.md) for the coding standard.

`test/e2e` runs a whole cluster in one test process (API server, scheduler,
controllers and two agents over real HTTP) and checks scheduling, scaling,
node failure, rolling updates and garbage collection, once with fake
containers and once with real ones. CI runs both on every push.

## Layout

```text
cmd/mkube/            runtime, node agent and control plane binary
cmd/minictl/          the kubectl-like client
internal/runtime/     namespaces, cgroups, pivot_root
internal/agent/       node agent (like the kubelet)
internal/api/         Node, Pod and Deployment types
internal/apiserver/   REST API and the state store (like etcd)
internal/scheduler/   picks a node for each pod
internal/controller/  Deployment and node-failure control loops
internal/client/      API server HTTP client
internal/manifest/    YAML manifests
test/e2e/             a whole cluster inside one test
examples/             ready-to-apply manifests
scripts/              rootfs builder, demo, coverage gate
.github/              CI, CodeQL, release, Dependabot, templates
LEARNING.md           how and why, chapter by chapter
```

## Limitations

This is a learning project, not a production system. Notably: no container
networking between nodes (pods use the host network or an isolated loopback),
no authentication on the API, no image pulling (images are directories on
each node), and all components poll instead of using watches.
[LEARNING.md](LEARNING.md) suggests how to add each of these as an exercise.

## The story behind the build

### Why I built it

I could write a Kubernetes manifest, but I couldn't have explained what
actually happens after `kubectl apply`: what a container is to the Linux
kernel, how the scheduler picks a node, or why a pod comes back when its node
dies. So I built a small orchestrator from the bottom up, on raw Linux
primitives, until each of those questions had an answer I had written myself.

### How I thought about it

Bottom up, one layer per chapter in [LEARNING.md](LEARNING.md): a container
runtime, a node agent, a control plane (API server, scheduler, controllers),
a `kubectl`-like CLI, a demo with CI, and the engineering standards.

The idea that ties it together is **reconciliation**: every component reads
the desired state, compares it with what it observes, and takes one step to
close the gap. Nobody tells the scheduler that a node died; it just stops
seeing that node as Ready. Every component talks only to the API server.

### The tools I chose, and the ones I didn't

| Need | I chose | I passed on | Why |
|---|---|---|---|
| Containers | Linux namespaces, cgroups (v1 and v2) and `pivot_root`, called directly from Go | Docker or containerd underneath | A container is just a process the kernel has been told to lie to. Doing the steps runc does, in about 400 lines, is the only way to see every one |
| Entering namespaces | Re-executing its own binary (`/proc/self/exe __init`) with clone flags | Calling `unshare()` from the running program | A Go program runs on many OS threads and `unshare` moves only one, so half the program would be inside the container. runc solves it the same way |
| Start signal | A pipe that carries the config only after the child is in its cgroup | Starting the command right away | Otherwise there is a moment where the user's command runs with no limits |
| State store | An in-memory store with a JSON snapshot written by temp file and atomic rename | etcd | One binary to run. The rename means a crash can never leave a half-written file |
| Concurrent writes | Optimistic concurrency with a `resourceVersion` and `409 Conflict` | Locks held between read and write | The same answer as Kubernetes to the lost-update problem, with no locks held |
| Watching for changes | Polling every 1 to 2 seconds | Watches and informers | Simple and robust at this size. With thousands of nodes it would melt the API server, which is why real Kubernetes uses watches, and why implementing one is listed as an exercise |
| Dependencies | Go's standard library plus one YAML parser | | Less code I haven't read |

### Trade-offs I accepted

- **Killing the agent kills its containers.** The runtime sets `PDEATHSIG` so
  a container dies with its parent. Real Kubernetes does the opposite with a
  shim process, so restarting the kubelet doesn't restart your containers.
  Re-adopting running containers is a documented exercise.
- **It is a learning project, not a production system:** no networking
  between nodes, no authentication on the API, no image pulling, and polling
  instead of watches. The README lists each limit.

### What I learned

- **Fakes pass where reality fails.** Unit tests with fake containers passed,
  but three real containers started at once from the same image raced on a
  temporary `.oldroot` directory inside the shared image. Only a test with
  real parallel containers found it; `pivot_root(".", ".")` needs no
  directory at all.
- **Strict rules find real problems.** Turning on 19 linters configured for
  the NASA/JPL rules found 80 issues in code that passed all its tests,
  including 41 unchecked errors (a cgroup could leak silently), HTTP servers
  with no timeouts, and files created world-readable. Splitting the deployment
  controller into a pure planning function made eight rollout cases testable
  with plain data.

### Skills this project shows

**Hard skills:** Linux internals (namespaces, cgroups v1 and v2, `pivot_root`,
`/proc`, signals), Go systems programming and concurrency, container runtime
design, distributed control loops, scheduling (filter and score), rolling
updates and self-healing, REST API design with optimistic concurrency, CLI
design, integration tests that run as root with real containers, an
end-to-end test of a whole cluster in one process, golangci-lint,
govulncheck, CodeQL and automated releases.

**Soft skills:** curiosity about the layer below the tool I use, honesty about
scope and limits, turning a confusing system into something I can teach, and
reading how real projects (runc, Kubernetes) solved a problem before
inventing my own answer.

I built this with Claude Code as a pair programmer. I set the direction, made
the design calls, reviewed every change and held it to the checks above.

## License

[MIT](LICENSE)
