# mcprack Documentation

![mcprack Documentation](mcprack-doc-en.svg)
![Packaging: deb](https://img.shields.io/badge/packaging-.deb-red?logo=debian&logoColor=white)

English documentation for [mcprack](https://github.com/VitexSoftware/mcprack) — an MCP and LLM gateway, catalog and client-configuration portal for MCP (Model Context Protocol) servers — and for the projects around it: the client sync tools, the Ansible collection and the MCP servers that ship a mcprack companion package.

## Contents

- **Getting Started** — what mcprack is, quickstart, installation and upgrading
- **Core Concepts** — architecture, relay and tokens, access control, credentials, audit
- **How-To Guides** — registering servers, granting access, connecting Claude Code and other clients, OAuth, verifying a configuration, key rotation, monitoring
- **Security** — authentication, two-factor authentication, fresh re-authentication, command and URL policies, the audit mirror, an internet-exposure checklist
- **Client Tools** — `mcprack-client`, `mcprack-sync-claude`, `-cursor`, `-vscode`, `mcprack-tui`
- **Automation** — the `vitexsoftware.mcprack` Ansible collection
- **MCP Servers with a Companion** — AbraFlexi, CNB Cache, Datovka, Facebook, filesystem, Grafana, Graylog, GroupOffice, IPEX, LibreNMS, Mastodon, Ollama, Pohoda, Relate, Semaphore, Snipe-IT, Subreg, Twitter/X, Wazuh, WebDriver, and more
- **Reference** — configuration, CLI, REST API, client formats, troubleshooting
- **Development** — packaging an MCP server with a companion, contributing

## Building Locally

### Prerequisites

```bash
sudo apt install python3-sphinx python3-shibuya-sphinx-theme
```

Or with pip:

```bash
pip install -r requirements.txt
```

### Build HTML

```bash
make html
# Output: build/html/index.html
```

Other formats: `make epub`, `make latex`, `make text`.

## Debian Package

The documentation is also distributed as a Debian package (`mcprack-doc-en`) that installs the built HTML to `/usr/share/doc/mcprack-doc-en/html/`.

```bash
dpkg-buildpackage -b --no-sign
sudo apt install ./mcprack-doc-en_*.deb
# Browse at http://localhost/mcprack-doc-en/  (requires Apache or Nginx)
```

Apache configuration is enabled automatically on install; an Nginx snippet is installed to `/usr/share/doc/mcprack-doc-en/mcprack-doc-en.nginx`.

## Documentation Standards

See [AGENTS.md](AGENTS.md). Key rules: English only; active voice; second person; reStructuredText; always name the language of a code block; only document released, implemented behaviour.

## Related Projects

| Project | Description |
|---|---|
| [mcprack](https://github.com/VitexSoftware/mcprack) | The web application, REST API and CLI |
| [mcprack-client](https://github.com/VitexSoftware/mcprack-client) | Shared library of the sync tools |
| [mcprack-sync-claude](https://github.com/VitexSoftware/mcprack-sync-claude) | Claude Desktop / Claude Code sync |
| [mcprack-sync-cursor](https://github.com/VitexSoftware/mcprack-sync-cursor) | Cursor sync |
| [mcprack-sync-vscode](https://github.com/VitexSoftware/mcprack-sync-vscode) | VS Code / Copilot sync |
| [mcprack-tui](https://github.com/VitexSoftware/mcprack-tui) | Terminal application |
| [mcprack-ansible-collection](https://github.com/VitexSoftware/mcprack-ansible-collection) | Ansible collection |
| [mcp-server-\*](https://github.com/VitexSoftware/mcprack#mcp-server-projects) companions | MCP servers with a `mcprack-mcp-server-*` companion package — see `source/servers/` |
