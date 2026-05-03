# Kyverno Development Guide

## Build Commands
- Build all: `make build-all`
- Build kyverno: `make build-kyverno`
- Build CLI: `make build-cli`

## Test Commands
- All tests: `make test`
- Unit tests: `make test-unit`
- Run single test: `go test ./path/to/package -run TestName`
- Code coverage: `make code-cov-report`

## Lint/Format Commands
- Format code: `make fmt`
- Check formatting: `make fmt-check`
- Fix imports: `make imports`
- Verify generated code: `make verify-codegen`

## Code Style Guidelines
- Follow standard Go conventions
- Use gofmt/goimports for formatting
- Include tests for all new code
- Use context.Context in functions that make external calls
- Avoid global state; prefer dependency injection
- Use API code generation for Kubernetes resources
- Handle errors explicitly; avoid empty catch blocks
- Log errors with appropriate context