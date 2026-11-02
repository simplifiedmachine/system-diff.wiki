# Roadmap

**0.1**:
- map, diff, the README section, hand-made pictures, PNG output and the LLM summary;
- the GitHub workflow;
- for working with AI coding agents: checkpoints, the live page, the Claude Code hook and `setup claude`, and the MCP
  server (see [With AI coding agents](With-AI-coding-agents)).

**Next**

- **A Claude Code plugin**: the hook, the skill and the MCP server installed from inside Claude Code (`/plugin`), with
  the package fetched on first use (`uvx system-diff mcp`).
- **PyPI**: releases through trusted publishing, so `pipx install system-diff` works.
- **`system-diff init`**: a first `system-diff.toml` from the repository's folders.
- **Readers as plugins**: other web frameworks' routes, notebooks, CLI entry points, Hydra/YAML configs, data folders.
