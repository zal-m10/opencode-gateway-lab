# Local validation of the public snapshot

Validation performed in a disposable golang:1.24-alpine container, without making inference requests or modifying the production deployment.

- gofmt applied to the four modified Go files.
- go test ./... completed successfully. All 15 packages reported [no test files]; this is not unit-test coverage.
- go vet ./... completed successfully.
- go build -trimpath -o /tmp/opencode2api ./cmd/opencode2api completed successfully.
- The built executable's -h command printed configuration, API listen, and WebUI listen options successfully.
- docker compose config --no-path-resolution --quiet completed successfully.
- Publication snapshot omits upstream Git history, production config, .env files, proxy secrets and raw captures.
- Automated credential-pattern screening found only the inherited UI example http://user:pass@host:port, reviewed as a placeholder.

These checks do not establish correct WARP cleanup, successful authentication with upstream, availability of free models, or resolution of HTTP 429. The public Docker deployment was not started as part of publication; the running production service was not restarted.
