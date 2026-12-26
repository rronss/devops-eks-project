# Docker Images

Four single-stage Dockerfiles for the **engine** and the **CLI**: one runtime image and one test image each. Jenkins (`Jenkinsfile.cli`, `Jenkinsfile.engine`) builds the runtime images from the **repo root** as context.

---

## Files

| File                                               | Image                                                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [`Dockerfile.cli`](Dockerfile.cli)                 | `sawectl` runtime image — `python:3.12-slim`, `cli/sawectl.py` + the two JSON schemas, non-root user, entrypoint `python sawectl.py`. No compiled binary inside. |
| [`Dockerfile.engine`](Dockerfile.engine)           | Engine runtime image — `engine/` with the `seyoawe.linux` binary, non-root user, `VOLUME /app/seyoawe-community`, port `8080`, health check. |
| [`Dockerfile.cli_test`](Dockerfile.cli_test)       | CLI tests only (local / ad-hoc). Default command: `pytest cli/tests-cli/ -v`. Not used by Jenkins.      |
| [`Dockerfile.engine_test`](Dockerfile.engine_test) | Engine tests only (local / ad-hoc). Default command: `pytest engine/tests-engine/ -v`. Not used by Jenkins. |

The engine binary is x86-64, so on an ARM machine add `--platform linux/amd64` to the engine builds.

---

## Build (from repo root)

```bash
docker build -f docker/Dockerfile.cli    -t sawe-cli:local    .
docker build -f docker/Dockerfile.engine -t sawe-engine:local .
```

Jenkins passes `--build-arg VERSION=<content of VERSION>`; the image records it as the `org.opencontainers.image.version` label.

---

## Tests

In CI the tests do not run inside Docker images. Jenkins creates a Python virtualenv on the agent and runs `pytest` for the unit and integration suites. For E2E it starts the engine image as a container and runs `pytest` against it (`ENGINE_URL`).

The two `*_test` Dockerfiles are for running the tests locally in a container:

```bash
docker build -f docker/Dockerfile.cli_test    -t cli-test    .
docker build -f docker/Dockerfile.engine_test -t engine-test .

# Unit and integration tests only (no engine needed)
docker run --rm cli-test    pytest cli/tests-cli/unit cli/tests-cli/integration -v
docker run --rm engine-test pytest engine/tests-engine/unit engine/tests-engine/integration -v
```

The default command of both images runs every suite, including E2E. The E2E tests need a running engine, so start one and point `ENGINE_URL` at it:

```bash
docker run -d --name sawe-engine -p 8080:8080 sawe-engine:local
docker run --rm -e ENGINE_URL=http://host.docker.internal:8080 cli-test
docker run --rm -e ENGINE_URL=http://host.docker.internal:8080 engine-test
docker rm -f sawe-engine
```

---

## Context

Builds use `.` (repo root) as context. The root [`.dockerignore`](../.dockerignore) excludes virtualenvs, `.git`, Terraform state and the infrastructure directories (`ansible/`, `jenkins/`, `k8s/`, `terraform/`, `configure-env/`, `docs/`, `monitoring/`).
