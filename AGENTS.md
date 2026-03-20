# AGENTS.md

## Cursor Cloud specific instructions

### Overview

**ctrsploit** is a Go CLI container security penetration testing toolkit. It produces two binaries: `ctrsploit` (full toolkit) and `checksec` (standalone security checker). Entry points: `cmd/ctrsploit/main.go` and `cmd/checksec/main.go`.

### Build & Run

- **Build**: `CGO_ENABLED=0 go build -o build/bin/ctrsploit ./cmd/ctrsploit/ && CGO_ENABLED=0 go build -o build/bin/checksec ./cmd/checksec/`
- **Run**: `./build/bin/ctrsploit --help`, `./build/bin/checksec`
- See `README.md` for Docker-based build instructions.

### Testing

- **Local tests**: `CGO_ENABLED=0 go test -count=1 -v ./...`
  - Several tests expect a privileged Docker container environment (cgroups, `.dockerenv`, seccomp). Failures in `env/noused`, `exploit/cgroupv1-release_agent`, `pkg/where`, `test/tmp`, and `util` are expected when running outside a container.
  - One test package (`exploit/CVE-2017-1002101`) has a pre-existing build error (mismatched function arguments in `exp_test.go`).
- **Docker-based tests**: `docker compose up --build` — runs tests inside a privileged `golang:1.16-alpine` container. Note: the test Dockerfile (`test/docker/Dockerfile`) is missing `git`, which causes dependency resolution failures. This is a pre-existing issue.

### Linting

- **Lint**: `golangci-lint run ./...` (installed at `$(go env GOPATH)/bin/golangci-lint`)
- Ensure `$(go env GOPATH)/bin` is on your PATH.
- Pre-existing lint warnings exist (unchecked errors, unused functions, style issues). These are not regressions.

### Docker

- Docker is required for the Docker-based test runner and for building release binaries.
- In Cloud Agent VMs, Docker requires `fuse-overlayfs` storage driver and `iptables-legacy` — see the Docker setup in the environment snapshot.
