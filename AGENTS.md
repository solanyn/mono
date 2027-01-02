# Agent Documentation

## Projects

- **cronprint**: Scheduled printing service (Go + IPP)
- **yield**: Property analysis tool (Go API + React frontend + Python AI agent)

## Build Patterns

**Go**:
- Check `go.mod` for dependencies
- Use `bazel build //cronprint:cronprint` to build
- Use `bazel run //cronprint:cronprint` to run
- Gazelle only supports one `go_deps.from_file` — yield deps use `go_deps.module()` in MODULE.bazel
- All `golang.org/x/` and Go deps must be compatible with Go SDK 1.23.6

**Yield**:
- Go API: `bazel build //yield/api:api`, `bazel test //yield/api:all`
- React frontend: `cd yield/web && pnpm dev` (CopilotKit deps don't sandbox well in Bazel)
- Python agent: `cd yield/agent && pip install -r requirements.txt && uvicorn main:app`
- Dev environment: `./yield/dev.sh` (starts postgres, dragonfly, Go API, Vite)

## Repository Structure

- Check `BUILD.bazel` files for all buildable targets
- `tools/` contains build tooling scripts
- `tools/lint/` contains format_multirun (gofumpt)

## Build System

Alias bazel to bazelisk for all builds:

```bash
alias bazel=bazelisk
bazel build //...
bazel test //...
bazel run //target:name
```

## Essential Commands

**Build and Test**:
```bash
bazel build //...
bazel test //...
```

**Formatting**:
```bash
bazel run //:format        # format all Go + Starlark files
bazel run //:format.check  # check formatting (CI)
```

**Containers**:
```bash
bazel build //cronprint:image
```

## Configuration Files

- `.bazeliskrc` - Aspect CLI configuration
- `MODULE.bazel` - Bzlmod dependencies
- `.bazelrc` - Bazel build options

## Development Workflow

1. Alias bazel to bazelisk: `alias bazel=bazelisk`
2. Test with `bazel test //...` before submitting
3. Check container builds with `bazel build //cronprint:image`
4. Format code with `bazel run //:format`

## External Dependencies

- **Aspect CLI**: Enhanced Bazel experience
- **Bzlmod**: Modern dependency management
- **rules_go**: Go language support
- **gazelle**: Go BUILD file generation
- **rules_oci**: Container image builds
- **rules_lint**: Code formatting (gofumpt)
