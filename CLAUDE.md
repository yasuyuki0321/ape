# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Does

**ape** (awscli parallel executer) is a Go CLI tool that runs AWS CLI commands across multiple AWS accounts simultaneously. It reads account configs (name + IAM Role ARN) from `.config.yaml`, assumes each role via STS, and fans out the given shell command in parallel goroutines with temporary credentials injected as environment variables.

## Commands

```bash
make build    # go build -o ape .
make test     # go test -v ./...
go test -v -run TestFunctionName ./pkg/utils/    # run a single test
```

Go 1.21.3 is required (see `go.mod`). No linter is configured.

CI cross-compiles for darwin/linux × amd64/arm64 on version tags (`v*`) and publishes GitHub Releases.

## Architecture

```
main.go          → calls cmd.Execute()
cmd/
  root.go        → rootCmd definition
  exec.go        → `ape exec` — loads accounts, previews, fans out goroutines
  config.go      → `ape config` (list/add/remove/test)
pkg/
  aws/aws.go     → STS AssumeRole, SetTempCredentials/ResetCredentials, ExecuteAWSCLI (sh -c)
  config/config.go → YAML config read/write, AddAccount/RemoveAccount, Role ARN validation
  utils/utils.go → Account struct, LoadAccountsFromConfig (viper), FilterAccounts, DisplayPreview
  logger/logger.go → slog JSON logger writing to ~/.psh_history
```

### Concurrency model

`exec.go` uses `sync.WaitGroup` + a buffered semaphore channel (capacity 5) to cap parallel STS calls. Each goroutine buffers its output in a `bytes.Buffer` and prints atomically to avoid interleaved output.

**Known hazard:** `SetTempCredentials`/`ResetCredentials` mutate process-global env vars (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`). Concurrent goroutines sharing the same process will race on these values — be aware when modifying the parallelism model.

### Config file

`.config.yaml` lives alongside the binary. It has an `accounts` list of `{name, roleArn}` pairs. The file is read two ways: via `viper` in `utils` and via raw `gopkg.in/yaml.v3` in `config` — keep both in sync when changing the schema.

### Filtering

`FilterAccounts` in `utils/utils.go` accepts comma-separated account names or glob wildcards via `--target`. Passed through as the `-t` / `--target` flag on `ape exec`.
