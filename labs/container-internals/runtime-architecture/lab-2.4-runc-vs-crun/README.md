# Lab 2.4 — Compare runc and crun

## Objective
Compare two OCI-compatible runtimes using the same rootfs and equivalent OCI configuration. Evaluate compatibility, lifecycle, isolation, diagnostics and startup performance. Produce a reproducible comparison rather than declaring a universal winner.

## Engineering questions
- Which OCI features are supported by each installed version?
- Do equivalent bundles produce equivalent process isolation?
- How do error messages and failure stages differ?
- What is the measured startup latency under controlled conditions?
- How do Docker or Podman select a runtime?

## Environment and fair methodology
Estimated effort: 5–7 hours. Use the disposable VM from Labs 2.1–2.3. Install `runc`, `crun`, `jq`, `time`, `procps`, `util-linux` and optionally `hyperfine`.

```bash
uname -a
runc --version
crun --version
runc features
crun features
```

If a feature command is unavailable, record `--help` and version output. For a fair test use the same kernel, VM resources, rootfs, workload and equivalent `config.json`; warm both runtimes; run multiple samples; report median and spread; document background load. Do not compare debug and release builds. A VM microbenchmark is not a universal performance result.

## Exercise 1 — Discover engine runtime configuration

```bash
command -v runc
command -v crun
docker info --format '{{json .Runtimes}}' | jq
docker info --format 'Default={{.DefaultRuntime}}'
podman info --debug
```

Run only commands for engines installed. Record binary paths, default runtime, configured runtimes and rootful/rootless differences. Do not change system defaults yet.

## Exercise 2 — Prepare equivalent bundles

Reuse the bundle from Lab 2.3 or create a fresh known rootfs. Suggested layout:

```text
comparison/
├── common-rootfs/
├── runc-bundle/config.json
└── crun-bundle/config.json
```

Use identical config files except for unavoidable runtime-specific changes. A shared rootfs must not be modified concurrently. Record a checksum/file manifest to prove both tests used the same rootfs. Confirm both configs specify the same command, namespaces, mounts, capabilities and resource limits.

## Exercise 3 — Functional lifecycle comparison

Run the same command under `runc`:

```bash
cd /path/to/runc-bundle
sudo runc create runc-compare
sudo runc start runc-compare
sudo runc state runc-compare
sudo runc exec runc-compare sh -c 'id; hostname; ps; mount | head'
sudo runc kill runc-compare TERM
sudo runc delete runc-compare
```

Repeat with `crun`:

```bash
cd /path/to/crun-bundle
sudo crun create crun-compare
sudo crun start crun-compare
sudo crun state crun-compare
sudo crun exec crun-compare sh -c 'id; hostname; ps; mount | head'
sudo crun kill crun-compare TERM
sudo crun delete crun-compare
```

Capture lifecycle success, process output, host PID, namespace inode values, cgroup membership, state output and warnings. Compare semantic behaviour rather than exact text/JSON formatting.

## Exercise 4 — Isolation and security settings

Test one property at a time:
1. non-root process user;
2. dropped capabilities;
3. `noNewPrivileges`;
4. read-only rootfs;
5. writable tmpfs;
6. conservative CPU and memory controls;
7. user namespace mappings, if supported.

For each, inspect `/proc/<host-pid>/status`, namespace links and cgroup files. Explain differences using version, kernel support or host configuration evidence. A successful command alone does not prove a runtime is more secure.

## Exercise 5 — Diagnostics comparison

Create controlled invalid configurations, one at a time:
- malformed JSON;
- nonexistent executable;
- invalid working directory;
- invalid mount;
- invalid or unsupported resource field.

Record exit code, stderr, whether runtime state was created, whether cleanup is needed and whether failure occurred at parse/create/start. Identify whether the cause is spec, runtime, kernel, host configuration or engine integration.

## Exercise 6 — Startup benchmark

Choose a deterministic short-lived command and identical bundle settings. Warm up both runtimes five times. Then collect at least 30 samples per runtime. Verify command syntax with each installed version's `--help`.

Example timing loop (use unique IDs):

```bash
for i in $(seq 1 30); do
  /usr/bin/time -f '%e' \
    sudo runc run --bundle /path/to/runc-bundle "runc-bench-$i" true \
    2>> evidence/runc-times.txt
done
```

Repeat with `crun`. If `run --bundle` syntax differs, adapt and document it. Report median, min/max and IQR or standard deviation, sample count, versions, VM/kernel and measurement boundaries. Distinguish full `run` lifecycle from create/start timings. Avoid interpreting tiny differences as meaningful without repeatability.

## Exercise 7 — Higher-level engine integration

If Docker or Podman supports selecting both runtimes, run equivalent test containers through each. Prefer an isolated engine config or separate test VM. Do not change a shared daemon's default without a snapshot and console access. Capture which runtime binary actually executed and explain the difference between an OCI runtime, container engine, image builder, registry client and orchestrator.

## Results table

| Dimension | runc | crun | Notes |
|---|---|---|---|
| Version/build | | | |
| Bundle accepted | | | |
| Lifecycle | | | |
| Namespace behaviour | | | |
| Cgroup behaviour | | | |
| Capabilities/no-new-privileges | | | |
| Read-only rootfs/tmpfs | | | |
| User namespace test | | | |
| Error diagnostics | | | |
| Median startup | | | |
| Measurement spread | | | |

## Failure injection
Test invalid JSON, missing executable/loader, read-only rootfs write, unsupported mount option, unavailable cgroup controller and invalid runtime binary path in a test-only engine config. Identify the responsible layer and recovery for each.

## Validation
- [ ] Recorded runtime/kernel versions.
- [ ] Used same rootfs and equivalent OCI config.
- [ ] Compared lifecycle and process execution.
- [ ] Compared namespaces, cgroups and security settings.
- [ ] Compared invalid configuration diagnostics.
- [ ] Collected repeated timings and reported spread.
- [ ] Documented limitations and cleaned all test state.

## Evidence layout

```text
week-08-runc-vs-crun/
├── README.md
├── bundles/common-config.json
├── evidence/
│   ├── versions.md
│   ├── functional-results.md
│   ├── isolation-comparison.md
│   ├── diagnostics.md
│   ├── runc-times.txt
│   ├── crun-times.txt
│   └── benchmark-summary.md
└── diagrams/runtime-comparison.mmd
```

Do not commit full rootfs images or host runtime state.

## Blog article
**runc vs crun: OCI Runtime Compatibility, Isolation and Startup Performance**. Put methodology before results. Explain sample count, environment, measurement boundaries and limitations. A valid result may be that both runtimes behaved equivalently for tested features, with a local performance difference.

## Cleanup
Delete each container using the runtime that created it:

```bash
sudo runc list
sudo crun list
sudo runc delete runc-compare 2>/dev/null || true
sudo crun delete crun-compare 2>/dev/null || true
```

Restore test-only engine configuration and verify the engine starts normally. Remove the comparison workspace only after confirming no runtime refers to it.

## References
- https://github.com/opencontainers/runc
- https://github.com/containers/crun
- https://github.com/opencontainers/runtime-spec
- https://github.com/opencontainers/runtime-tools
- https://docs.docker.com/engine/daemon/alternative-runtimes/
- https://docs.podman.io/
