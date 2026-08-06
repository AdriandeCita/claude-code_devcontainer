# Claude Code Devcontainer

A ready-to-use [dev container](https://containers.dev/) for working with [Claude Code](https://github.com/anthropics/claude-code) in an isolated, network-locked environment.

## What's inside

- **Node 20** base image with zsh (powerline10k), git-delta, fzf, gh, and common CLI tools
- **Claude Code** and [OpenSpec](https://github.com/Fission-AI/OpenSpec) installed globally
- **Egress firewall** (`init-firewall.sh`) that runs on container start and locks outbound traffic to an allowlist (GitHub, npm, PyPI, Anthropic API, VS Code marketplace, etc.), rejecting everything else
- Persistent volumes for shell history and Claude Code config across rebuilds

## Usage

1. Open this folder in VS Code (or any [devcontainer.json](https://containers.dev/)-compatible editor).
2. Run **Dev Containers: Reopen in Container**.
3. The firewall initializes automatically on start; run `claude` once the container is ready.

## Customization

- **Allowed domains**: edit the `for domain in ...` list in `.devcontainer/init-firewall.sh`.
- **Tool versions**: adjust the `build.args` in `devcontainer.json` (`CLAUDE_CODE_VERSION`, `GIT_DELTA_VERSION`, `ZSH_IN_DOCKER_VERSION`).
- **Timezone**: set the `TZ` environment variable on your host, or override the `TZ` build arg.

## Requirements

- Docker with `NET_ADMIN`/`NET_RAW` capabilities available to containers (needed for the firewall's `iptables`/`ipset` rules).

## License

MIT — see [LICENSE](LICENSE).
