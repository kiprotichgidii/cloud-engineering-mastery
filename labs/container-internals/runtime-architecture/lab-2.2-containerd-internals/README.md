# Lab 2.2 — Work Directly with containerd

## Objective
Use containerd without Docker as the primary interface. Investigate namespaces, image metadata, content blobs, snapshots, containers, tasks and shims. Compare low-level `ctr` with `nerdctl`.

## Engineering questions
- How does a containerd namespace differ from a Linux kernel namespace?
- How are image metadata, content blobs, snapshots, containers and tasks related?
- Why can an image exist without a running container?
- Why are container metadata and an executing task separate?
- What does `nerdctl` provide beyond `ctr`?

## Environment and safety
Estimated effort: 6–8 hours. Use a disposable VM with containerd, matching `runc`, `ctr`, `nerdctl`, `jq`, `psmisc` and `procps`. Snapshot first. Do not modify containerd's root/state directories while it runs. Use a dedicated namespace `runtime-lab`. Avoid running two daemons against the same root/state directories.

```bash
uname -a
containerd --version
ctr version
nerdctl version
runc --version
sudo systemctl status containerd --no-pager
sudo containerd config dump | head -200
```

Record socket, root, state and snapshotter configuration. CLI options vary by version; consult each command's `--help`.

## Exercise 1 — containerd namespaces

A containerd namespace is a logical partition within one daemon, not a Linux kernel namespace.

```bash
sudo ctr namespaces list
sudo ctr namespaces create runtime-lab
sudo ctr namespaces list
sudo ctr images list
sudo ctr --namespace runtime-lab images list
sudo ctr containers list
sudo ctr --namespace runtime-lab containers list
```

Which namespaces exist? Are images visible across namespaces? Does creating this namespace create a PID or network namespace? Explain why Docker-managed resources may appear under `moby`.

## Exercise 2 — Image metadata and content store

```bash
sudo ctr --namespace runtime-lab images pull docker.io/library/busybox:1.36
sudo ctr --namespace runtime-lab images list
sudo ctr --namespace runtime-lab images check
sudo ctr --namespace runtime-lab images info docker.io/library/busybox:1.36
sudo ctr --namespace runtime-lab content list
```

Choose a digest and inspect it:

```bash
sudo ctr --namespace runtime-lab content info <DIGEST>
```

Identify manifest/index, config and layer blobs. Explain content-addressing, integrity and deduplication. Multi-platform images may have an image index pointing to platform-specific manifests; do not assume one manifest per tag.

## Exercise 3 — Snapshotter investigation

```bash
sudo ctr --namespace runtime-lab snapshots list
sudo ctr --namespace runtime-lab containers create \
 docker.io/library/busybox:1.36 runtime-lab-container \
 sh -c 'while true; do sleep 30; done'
sudo ctr --namespace runtime-lab snapshots list
sudo ctr --namespace runtime-lab containers list
sudo ctr --namespace runtime-lab containers info runtime-lab-container
```

Identify the configured snapshotter and the container's writable snapshot. Explain how read-only image layers and a writable container layer are related. Create a second container and compare snapshot records. Correlate with OverlayFS concepts from Lab 1.2.

## Exercise 4 — Container object versus task

```bash
sudo ctr --namespace runtime-lab tasks start -d runtime-lab-container
sudo ctr --namespace runtime-lab tasks list
sudo ctr --namespace runtime-lab tasks info runtime-lab-container
sudo ctr --namespace runtime-lab tasks ps runtime-lab-container
sudo ps -eo pid,ppid,stat,comm,args --forest \
 | grep -E 'containerd|containerd-shim|busybox' | grep -v grep
```

A container object stores configuration and runtime metadata; a task represents an executing process. Stop and remove in order:

```bash
sudo ctr --namespace runtime-lab tasks kill runtime-lab-container
sudo ctr --namespace runtime-lab tasks delete runtime-lab-container
sudo ctr --namespace runtime-lab containers delete runtime-lab-container
```

Explain why deleting metadata is not equivalent to stopping the process.

## Exercise 5 — Compare nerdctl

```bash
sudo nerdctl --namespace runtime-lab run -d \
 --name runtime-lab-nerdctl docker.io/library/busybox:1.36 \
 sh -c 'while true; do sleep 30; done'
sudo nerdctl --namespace runtime-lab ps
sudo nerdctl --namespace runtime-lab inspect runtime-lab-nerdctl
sudo ctr --namespace runtime-lab tasks list
sudo ctr --namespace runtime-lab containers list
```

Compare CLI ergonomics, image handling, networking, volumes, ports, logs and lifecycle. `nerdctl` provides Docker-compatible workflows and integrations; it is not simply an alias for `ctr`.

```bash
sudo nerdctl --namespace runtime-lab rm -f runtime-lab-nerdctl
```

## Exercise 6 — Shim investigation

While a task is running:

```bash
sudo pgrep -af containerd-shim
sudo pstree -ap "$(pidof containerd)"
sudo ps -eo pid,ppid,lstart,stat,comm,args --forest
```

Identify the lab shim and record PID, parent, arguments, container ID and relevant FDs. Explain how a shim helps isolate workload lifecycle from the daemon and supports stdio/exit-status handling. Treat implementation details as version-dependent.

## Exercise 7 — Controlled daemon restart

In the disposable VM only:

```bash
sudo nerdctl --namespace runtime-lab run -d \
 --name runtime-lab-restart busybox:1.36 \
 sh -c 'while true; do sleep 10; done'
sudo systemctl restart containerd
sudo systemctl status containerd --no-pager
sudo nerdctl --namespace runtime-lab ps
sudo ps -eo pid,ppid,stat,comm,args --forest \
 | grep -E 'containerd|containerd-shim|runtime-lab-restart' | grep -v grep
```

Record whether the task survives and whether the client reconnects. Behaviour depends on versions and configuration; do not assume every restart is transparent. Remove the workload after collecting evidence.

## Failure injection
- Pull/create from a missing image.
- Use a nonexistent process executable.
- Create container metadata without starting a task and compare listings.
- Restart the daemon and observe workload state.
- Create an image in `runtime-lab`, then query the default namespace.
- Inspect snapshotter/controller errors without manually corrupting containerd storage.

For each failure, record symptom, evidence, failing layer, root cause and recovery.

## Validation
- [ ] Created a containerd namespace and distinguished it from kernel namespaces.
- [ ] Inspected image digests and content.
- [ ] Identified snapshotter and writable snapshots.
- [ ] Created a container object and separately started a task.
- [ ] Compared `ctr` and `nerdctl`.
- [ ] Located the shim and tested daemon restart behaviour.

## Evidence layout

```text
week-06-containerd/
├── README.md
├── evidence/
│   ├── versions-config.md
│   ├── namespaces.txt
│   ├── image-content.txt
│   ├── snapshots.txt
│   ├── container-task.md
│   ├── shim-processes.txt
│   └── daemon-restart.md
└── diagrams/containerd-object-model.mmd
```

## Blog article
**Inside containerd: Namespaces, Content Stores, Snapshots, Tasks and Shims**. Diagram the relationships between image metadata, content blobs, snapshots, container objects, tasks and shims. Include a measured `ctr`/`nerdctl` comparison.

## Cleanup

```bash
sudo nerdctl --namespace runtime-lab rm -f runtime-lab-restart 2>/dev/null || true
sudo ctr --namespace runtime-lab tasks list
sudo ctr --namespace runtime-lab containers list
```

Remove remaining tasks/containers through supported commands. Remove the namespace only when empty:

```bash
sudo ctr namespaces remove runtime-lab
```

Never manually delete containerd root/state directories.

## References
- https://containerd.io/
- https://github.com/containerd/containerd
- https://github.com/containerd/nerdctl
- https://github.com/opencontainers/image-spec
- https://github.com/opencontainers/runtime-spec
