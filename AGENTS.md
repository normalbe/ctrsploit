## Cursor Cloud specific instructions

### Overview

**ctrsploit** is a container security penetration testing CLI tool written in Go. It compiles to two static binaries: `ctrsploit` (main tool) and `checksec` (standalone security checker). There is no frontend, backend API, or database.

### Build & Run

- Build: `CGO_ENABLED=0 go build -o build/bin/ctrsploit ./cmd/ctrsploit/ && CGO_ENABLED=0 go build -o build/bin/checksec ./cmd/checksec/`
- Run: `./build/bin/ctrsploit --help`, `./build/bin/checksec --help`
- Lint: `go vet ./...`
- Test (local): `CGO_ENABLED=0 go test -count=1 -v ./...`

### Known caveats

- **`go vet` has a pre-existing failure** in `exploit/CVE-2017-1002101/exp_test.go` (wrong number of arguments in `Deploy` call). This is not a regression.
- **Several tests fail when run outside a privileged Docker container.** Tests in `env/noused`, `pkg/where`, `exploit/cgroupv1-release_agent`, `test/tmp`, and `util` depend on cgroup v1 mounts, Docker-specific file paths, or privileged operations. These failures are expected on the host/cloud VM.
- **`docker compose up test`** (the project's official full test suite) requires Docker. The test Dockerfile (`test/docker/Dockerfile`) is missing `apk add git`, which causes Go module resolution to fail. This is a pre-existing repo issue.
- **Docker must be started manually** if container-based tests or builds are needed: `sudo dockerd &>/tmp/dockerd.log &` — wait a few seconds, then verify with `docker info`.
