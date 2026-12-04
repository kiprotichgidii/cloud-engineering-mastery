# Lab 2.1 — Trace the Docker Container Lifecycle

## Objective
Trace a container from the Docker CLI through the Engine API, `dockerd`, containerd, containerd-shim and the OCI runtime to the Linux kernel. Validate the architecture on your own versions rather than assuming every release has an identical process tree.

## Engineering questions
- Which component receives the CLI request, and over which transport?
- What work is delegated to containerd?
- Why does containerd use a shim?
- When is `runc` invoked, and does it remain alive for the container lifetime?
- Which component owns the workload after startup?
- How do create, start, stop, kill and remove differ?

## Environment and safety
Estimated effort: 5–7 hours. Use a disposable Ubuntu 24.04/Debian 13 VM (2–4 vCPU, 4–8 GB RAM) with Docker Engine, `curl`, `jq`, `psmisc`, `procps`, `strace` and `lsof`. Snapshot first. Never expose an unauthenticated Docker TCP API; rootful Docker socket access is effectively host-root access. Use only lab containers and do not kill daemon/shim processes during the initial investigation.

Record versions:

```bash
date -Is
uname -a
docker version
docker info
containerd --version
runc --version
```

## Architecture hypothesis

```text
docker CLI -- Docker Engine API/Unix socket --> dockerd
    --> containerd --> containerd-shim --> runc (create/start)
    --> Linux kernel namespaces, cgroups, mounts and process
```

The diagram is a model to verify. Internal APIs and process relationships can change by release and packaging.

## Exercise 1 — Baseline host inspection

```bash
sudo systemctl status docker --no-pager
sudo systemctl status containerd --no-pager
sudo ss -lxnp | grep -E 'docker|containerd' || true
sudo ps -eo pid,ppid,user,comm,args --forest \
  | grep -E 'dockerd|containerd|containerd-shim|runc' | grep -v grep
docker info --format '{{json .}}' | jq '{
 ServerVersion,StorageDriver,CgroupDriver,CgroupVersion,
 DefaultRuntime,Runtimes,DockerRootDir
}'
```

Record sockets, service ownership, runtime configuration, cgroup version/driver and storage driver. Does a shim exist before a lab container is started?

## Exercise 2 — Create a traceable workload

```bash
docker pull busybox:1.36
docker image inspect busybox:1.36 \
  --format 'ID={{.Id}} RepoDigests={{json .RepoDigests}}'
docker run -d --name runtime-lab-sleeper \
  --hostname runtime-lab-host busybox:1.36 \
  sh -c 'while true; do sleep 30; done'
docker inspect runtime-lab-sleeper | jq '.[0] | {
 Id,State,Path,Args,Config,HostConfig,GraphDriver
}'
docker top runtime-lab-sleeper -ef
docker stats --no-stream runtime-lab-sleeper
```

Find its host PID:

```bash
PID=$(docker inspect -f '{{.State.Pid}}' runtime-lab-sleeper)
sudo ps -o pid,ppid,user,stat,comm,args -p "$PID"
sudo readlink /proc/"$PID"/exe
sudo cat /proc/"$PID"/cgroup
sudo ls -l /proc/"$PID"/ns
```

Explain why `State.Pid` is a host PID and what the namespace links identify.

## Exercise 3 — Correlate the shim and workload

```bash
sudo pstree -ap "$(pidof dockerd)"
sudo ps -eo pid,ppid,lstart,stat,comm,args --forest \
  | grep -E 'dockerd|containerd|containerd-shim|runtime-lab|runc' \
  | grep -v grep
sudo pgrep -af containerd-shim
```

Identify the shim associated with the container ID. Record PID, parent, arguments, runtime path (if visible), relevant FDs and sockets:

```bash
sudo lsof -p <SHIM_PID> | head -80
sudo ls -l /proc/<SHIM_PID>/fd
```

Explain why the shim can outlive the short-lived `runc` create/start process. Do not treat a specific shim command line as a stable interface.

## Exercise 4 — Compare host and container views

```bash
sudo lsns -p "$PID"
sudo readlink /proc/1/ns/pid
sudo readlink /proc/"$PID"/ns/pid
sudo readlink /proc/"$PID"/ns/mnt
sudo readlink /proc/"$PID"/ns/net
sudo cat /proc/"$PID"/status | grep -E '^(Name|Pid|PPid|NSpid|Cap)'
docker exec runtime-lab-sleeper sh -c \
 'readlink /proc/1/ns/pid; ps; head -20 /proc/mounts'
```

Compare PID, mount and network namespace identities, process visibility, capabilities and cgroup membership. State which controls are enforced by the kernel and which are coordinated by userspace.

## Exercise 5 — Observe lifecycle transitions

```bash
docker stop --time 10 runtime-lab-sleeper
docker inspect -f '{{json .State}}' runtime-lab-sleeper | jq
docker start runtime-lab-sleeper
docker kill runtime-lab-sleeper
docker inspect -f '{{json .State}}' runtime-lab-sleeper | jq
docker rm runtime-lab-sleeper
```

After each step inspect process and shim state. Explain graceful stop versus forced kill, and container metadata removal versus image deletion.

## Exercise 6 — Observe daemon API activity

Terminal A:

```bash
sudo journalctl -fu docker
```

Terminal B:

```bash
docker create --name runtime-lab-created busybox:1.36 sleep 600
docker start runtime-lab-created
docker stop runtime-lab-created
docker rm runtime-lab-created
```

Optional local socket inspection (do not enable remote TCP access):

```bash
sudo curl --unix-socket /var/run/docker.sock http://localhost/_ping
sudo curl --unix-socket /var/run/docker.sock http://localhost/version | jq
```

Optional CLI-side syscall trace:

```bash
sudo strace -ff -tt -o evidence/docker-cli \
  -e trace=connect,sendto,recvfrom docker run --rm busybox:1.36 true
```

Explain what a client syscall trace demonstrates and what it cannot show about daemon-to-daemon RPCs.

## Failure injection
1. Pull a nonexistent image tag and identify the failing stage.
2. Run a process that exits immediately; inspect final state and shim cleanup.
3. Compare graceful stop and forced kill.
4. In the disposable VM only, stop Docker, observe client errors, then restart it.
5. Inspect runtime configuration; do not change it without a snapshot and console recovery.

For each: symptom, evidence, failing layer, root cause, recovery.

## Validation
- [ ] Identified Docker API transport, daemon, containerd and sockets.
- [ ] Correlated container ID, shim and host workload PID.
- [ ] Inspected namespaces and cgroups.
- [ ] Observed create/start/stop/kill/remove.
- [ ] Explained shim versus `runc` lifecycle.
- [ ] Repeated after reboot.

## Evidence layout

```text
week-05-docker-lifecycle/
├── README.md
├── evidence/
│   ├── versions.txt
│   ├── sockets.txt
│   ├── process-tree.txt
│   ├── inspect.json
│   ├── namespaces-cgroups.txt
│   └── observations.md
└── diagrams/docker-container-create.mmd
```

Sanitize logs and never commit credentials, environment secrets or unrelated host data.

## Blog article
**From Docker CLI to the Linux Kernel: Tracing a Container's Lifecycle**. Include a sequence diagram, version matrix, process tree and evidence-backed explanation of the shim. Label release-specific observations as such.

## Cleanup

```bash
docker rm -f runtime-lab-sleeper runtime-lab-created 2>/dev/null || true
docker image rm busybox:1.36 2>/dev/null || true
```

Do not delete Docker's data root as a cleanup shortcut.

## References
- https://docs.docker.com/engine/
- https://docs.docker.com/reference/api/engine/
- https://containerd.io/
- https://github.com/opencontainers/runtime-spec
- https://github.com/opencontainers/runc
- https://man7.org/linux/man-pages/man7/namespaces.7.html
