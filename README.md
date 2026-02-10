# Copilot Container

A Docker container with GitHub Copilot CLI pre-installed and ready to use.

This project follows the same pattern as the other agent containers: run the CLI in an isolated environment with persistent config storage and your local workspace mounted at `/workspace`.

## Quick Start

### Using the Helper Script (Recommended)

```bash
# Download and install
curl -o ~/.local/bin/copilot-container https://raw.githubusercontent.com/nezhar/copilot-container/main/bin/copilot-container
chmod +x ~/.local/bin/copilot-container

# Run Copilot CLI
copilot-container
```

Make sure `~/.local/bin` is in your PATH, or install system-wide with `sudo`:

```bash
sudo curl -o /usr/local/bin/copilot-container https://raw.githubusercontent.com/nezhar/copilot-container/main/bin/copilot-container
sudo chmod +x /usr/local/bin/copilot-container
```

### Using Docker Directly

```bash
docker run --rm -it \
  -v "$(pwd):/workspace" \
  -v "$HOME/.config/copilot-container:/config" \
  -e "HOME=/config" \
  nezhar/copilot-cli:latest
```

## Helper Script Options

```bash
copilot-container --help
copilot-container --pull
copilot-container --shell
copilot-container "review this repo and suggest improvements"
copilot-container --proxy
copilot-container --datasette
copilot-container -- --experimental
```

## Configuration

Copilot CLI stores user settings under `~/.copilot`. The helper script mounts `~/.config/copilot-container` to `/config` and sets `HOME=/config`, so Copilot data is persisted at `/config/.copilot` inside the container.

For token-based auth, set `GH_TOKEN` or `GITHUB_TOKEN` before launching the container.

## Optional API Logging

Enable API logging through a forward proxy and store requests/responses in SQLite:

```bash
copilot-container --proxy
```

Logs are stored at:

```
~/.config/copilot-container/proxy/logs.db
```

To explore logs in a web UI, start Datasette:

```bash
copilot-container --datasette
```

Datasette is available at `http://localhost:8001`.

## Build Locally

```bash
docker compose build
```

## Shell Completion

```bash
mkdir -p ~/.local/share/bash-completion/completions
cp completions/copilot-container ~/.local/share/bash-completion/completions/
```

## Related Projects

- `codex-container`
- `opencode-container`
- `claude-container`
- `devstral-container`
- `gemini-container`
