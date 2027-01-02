# tl;dr

News aggregation service with SvelteKit frontend and Rust backend.

## Features

- News aggregation and summarization
- SvelteKit frontend with TypeScript
- Rust backend with protobuf API
- Hermetic cross-compilation via Nix

## Development

```bash
# Frontend development server
bazelisk run //tldr/frontend:dev

# Backend server
bazelisk run //tldr/backend:tldr-backend

# Build all
bazelisk build //tldr/...
```

## Usage

Frontend runs on `http://localhost:5173`, backend on `http://localhost:8080`
