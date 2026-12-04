# Lab 2.3 — Build and Run an OCI Runtime Bundle

## Objective
Build a minimal OCI runtime bundle, inspect `config.json`, and use `runc` directly to create, start, inspect, execute in, kill and delete a container without Docker or containerd managing its lifecycle.

## Engineering questions
- What files make up an OCI bundle?
- What does `config.json` control?
- How does `runc` translate configuration into kernel namespaces, mounts, cgroups and a process?
- What is the difference between `runc create` and `runc start`?
- Which fields are portable specifications and which depend on host/runtime support?

## Environment and safety
Estimated effort: 6–8 hours. Disposable Ubuntu 24.04/Debian 13 VM with `runc`, `umoci`, `skopeo`, `jq`, `tar`, `util-linux`, `iproute2` and `procps`. Root privileges are required for many operations. Snapshot first; retain console access. Never use host `/` as rootfs or bind-mount sensitive host paths. Use container ID `oci-runtime-lab`.

```bash
runc --version
uname -r
runc --help
```

## Bundle anatomy

```text
bundle/
├── config.json
└── rootfs/
    ├── bin/
    ├── etc/
    ├── proc/
    ├── sys/
    └── dev/
```

The OCI Runtime Specification defines configuration and lifecycle semantics. It does not require identical runtime internals.

## Exercise 1 — Prepare rootfs

```bash
sudo mkdir -p /var/tmp/oci-runtime-lab/bundle
sudo chown "$USER":"$USER" /var/tmp/oci-runtime-lab
cd /var/tmp/oci-runtime-lab/bundle
mkdir rootfs
```

Preferred: use `umoci` to unpack an OCI image:

```bash
umoci init --layout /var/tmp/oci-runtime-lab/image
skopeo copy docker://docker.io/library/busybox:1.36 \
 oci:/var/tmp/oci-runtime-lab/image:busybox
umoci unpack --image /var/tmp/oci-runtime-lab/image:busybox \
 /var/tmp/oci-runtime-lab/unpacked
```

Use the rootfs path produced by your installed `umoci` version as the bundle's `rootfs`, or use the minimal rootfs from Lab 1.2. Verify the intended executable exists and record source image digest and provenance.

## Exercise 2 — Generate and inspect config

```bash
cd /var/tmp/oci-runtime-lab/bundle
sudo runc spec
jq '{ociVersion,process,root,hostname,mounts,linux}' config.json
```

Review:
- `ociVersion`;
- `process.args`, `cwd`, `env`, `user`, capabilities and `noNewPrivileges`;
- `root.path` and `root.readonly`;
- mount destinations, types, sources and options;
- Linux namespaces, UID/GID mappings and resource controls.

The generated configuration is a starting point, not a hardened production policy. Back it up:

```bash
sudo cp config.json config.generated.json
```

## Exercise 3 — Customize and validate

Set a deterministic command available inside rootfs, for example:

```json
"args": ["sh", "-c", "echo OCI bundle started; sleep 600"]
```

Set a lab hostname and retain generated mounts for the first run. Do not add host-sensitive bind mounts. Validate:

```bash
jq empty config.json
```

Explain every changed field and confirm the executable path exists inside rootfs.

## Exercise 4 — Create and start

```bash
sudo runc create oci-runtime-lab
sudo runc list
sudo runc state oci-runtime-lab
sudo runc start oci-runtime-lab
sudo runc list
sudo runc state oci-runtime-lab
```

Inspect the host process tree:

```bash
sudo ps -eo pid,ppid,stat,comm,args --forest \
 | grep -E 'runc|oci-runtime-lab|sleep|sh' | grep -v grep
```

Use the init PID from `runc state`:

```bash
sudo ls -l /proc/<INIT_PID>/ns
sudo cat /proc/<INIT_PID>/cgroup
sudo cat /proc/<INIT_PID>/status | grep -E '^(Name|Pid|PPid|NSpid|Cap)'
```

Explain the difference between bundle configuration, runtime state and the running process.

## Exercise 5 — Exec and inspect

```bash
sudo runc exec oci-runtime-lab sh -c \
 'hostname; id; ps; mount | head -30; head /proc/1/status'
```

Compare hostname, PID 1, mount table, visible devices and capabilities with the host. If exec fails, capture the error and inspect runtime state before attempting recovery.

## Exercise 6 — Change one isolation property at a time

Delete and recreate between tests. Investigate:
1. read-only rootfs and which paths require write access;
2. dropping a capability and observing a denied operation;
3. `noNewPrivileges`;
4. conservative CPU/memory controls using the OCI Linux resources structure;
5. namespace configuration versus the kernel evidence from Lab 1.1.

Never add broad capabilities such as `CAP_SYS_ADMIN` just to make a test pass. Document the security consequences.

## Exercise 7 — Lifecycle

```bash
sudo runc state oci-runtime-lab
sudo runc kill oci-runtime-lab TERM
sudo runc list
sudo runc kill oci-runtime-lab KILL
sudo runc delete oci-runtime-lab
sudo runc list
```

Explain `create`, `start`, `state`, `exec`, `kill` and `delete`. `runc` is an OCI runtime; it is not a complete image builder, registry client or orchestration platform.

## Failure injection
- Set `process.args` to a nonexistent executable.
- Use a dynamic binary without its loader/library.
- Configure a controlled invalid mount and record failure stage.
- Make rootfs read-only and attempt a write.
- Introduce invalid JSON, validate with `jq`, then restore.
- Inspect stale runtime state after an interrupted run; use supported cleanup rather than deleting runtime directories.

For each, document symptom, evidence, root cause and recovery.

## Validation
- [ ] Built a bundle with `config.json` and `rootfs`.
- [ ] Recorded rootfs provenance/digest.
- [ ] Explained process, root, mount and Linux config fields.
- [ ] Ran lifecycle directly through `runc`.
- [ ] Inspected host PID, namespaces and cgroups.
- [ ] Executed a process inside the container.
- [ ] Tested at least two isolation controls and cleaned up.

## Evidence layout

```text
week-07-oci-bundle/
├── README.md
├── bundle/config.example.json
├── evidence/
│   ├── versions.txt
│   ├── rootfs-provenance.md
│   ├── config-analysis.md
│   ├── lifecycle-state.json
│   ├── namespaces-cgroups.txt
│   └── failure-injection.md
└── diagrams/runc-lifecycle.mmd
```

Commit sanitized example configuration, not a full rootfs or runtime state. Remove host-specific paths and secrets.

## Blog article
**Building an OCI Runtime Bundle: Running Containers with runc Without Docker**. Show create/start/state/exec/kill/delete and explain how the OCI specification separates image format from runtime configuration.

## Cleanup

```bash
sudo runc kill oci-runtime-lab KILL 2>/dev/null || true
sudo runc delete oci-runtime-lab 2>/dev/null || true
sudo runc list
```

Inspect and unmount any remaining lab mounts before removing the exact workspace:

```bash
sudo rm -rf /var/tmp/oci-runtime-lab
```

## References
- https://github.com/opencontainers/runtime-spec
- https://github.com/opencontainers/runc
- https://github.com/opencontainers/image-spec
- https://github.com/opencontainers/umoci
- https://github.com/containers/skopeo
- https://man7.org/linux/man-pages/man7/namespaces.7.html
