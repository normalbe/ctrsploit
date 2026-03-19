# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

ctrsploit is a container security penetration testing toolkit written in Go. It produces two CLI binaries: `ctrsploit` (full toolkit) and `checksec` (standalone security checker). See `README.md` for usage details.

### Build

```bash
CGO_ENABLED=0 go build -o ./bin/ctrsploit ./cmd/ctrsploit/
CGO_ENABLED=0 go build -o ./bin/checksec ./cmd/checksec/
```

### Lint

```bash
go vet ./...
```

Note: `go vet` reports a pre-existing compilation error in `exploit/CVE-2017-1002101/exp_test.go` (wrong argument count in `Deploy` call). This is not caused by agent changes.

### Test

```bash
CGO_ENABLED=0 go test -count=1 -v ./...
```

Several tests are expected to fail outside a privileged Docker container because they probe Linux cgroup v1 mounts, Docker-specific paths, and `/proc` chroot behavior. The project's `docker-compose.yml` runs tests inside a privileged container with `TEST_IN_DOCKER=true` for full coverage. In the Cloud Agent VM (which is itself a Docker container), expect failures in:

- `env/noused` — `TestGetContainerFullId` (no `/docker/` in cgroup path)
- `exploit/cgroupv1-release_agent` — `TestMountCgroup` (no cgroup v1 mount)
- `pkg/where` — `TestCheckDockerEnvExists` (`.dockerenv` exists in the VM container, test expects it absent)
- `test/tmp` — `TestCheckMountDestOnProcChroot` (proc mount limitation)
- `util` — `TestStat` (cgroup v1 mountpoint missing; panics due to nil pointer)

These are environment-dependent, not code bugs.

### Running the CLI

After building, exercise core functionality with:

```bash
./bin/ctrsploit env where    # detect container type
./bin/ctrsploit checksec     # check security posture
./bin/checksec auto          # standalone security check
```
