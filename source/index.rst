.. title:: mcprack Documentation

Welcome to mcprack's documentation!
===================================

.. image:: _static/project-logo.svg
   :alt: mcprack logo
   :align: center
   :width: 96px

.. image:: _static/images/caterpillar-hero.png
   :alt: mcprack mascot: a caterpillar hero with a sword
   :align: center
   :width: 480px

**mcprack** is an MCP and LLM gateway, catalog and client-configuration portal for `MCP
<https://modelcontextprotocol.io/>`_ (Model Context Protocol) servers. An
administrator registers MCP servers once; every user gets one aggregate MCP URL
for their permitted subscriptions and a ready-to-use configuration for Cline,
Claude Desktop, Claude Code, Cursor, VS Code or Hermes. Users can browse all registered servers
and request access from an administrator. Clients never start a local process
and never see a backend credential: they talk to a per-user FastMCP composition
endpoint on the mcprack server.

**Versions 1.10 and 1.11** add named server groups and aggregate presets (every
preset is an aggregate endpoint of its own), a web chat with tool-call approval,
and an OpenAI-compatible LLM gateway (``/llm/v1``) with per-user keys, model
grants and a usage and cost ledger. Cline and Hermes join the generated client
configurations.

**Version 1.9** adds an authenticated MCP management endpoint for AI agents. An
agent can manage the signed-in user's subscriptions and personal server
configuration, while administrators additionally receive catalog, user and
access-management tools. It also centres on a per-user FastMCP composition
endpoint and aggregate client configurations, with an optional per-server config mode
(``?mode=servers`` / ``--per-server``), server subscription requests and a
separate discovery page. It also includes two-factor authentication (required for
administrators), fresh re-authentication for dangerous administrator actions, a
tamper-evident audit mirror, command and URL policies, classified start-up
diagnostics, ``mcprack user config verify`` and a secret-free Claude Code
configuration format.

Key Features
------------

- **One catalog, many clients**: generated configuration for Claude Desktop,
  Claude Code, Cursor and VS Code / GitHub Copilot.
- **One aggregate endpoint**: the per-user FastMCP composition exposes tools,
  resources and prompts from subscribed servers under stable namespaces.
  Download ``?mode=servers`` when you prefer one relay URL per selected server.
- **Per-server access**: users browse the registry, request denied access, and
  can copy an individual relay URL from a permitted server's detail card.
  Administrators may use every enabled server unless explicitly denied.
- **Credentials stay on the server**: shared credentials live in Vaultwarden or in
  an encrypted local store, and are injected when a request arrives. Users can
  override individual values for themselves.
- **Access control**: per-user server permissions, configuration templates,
  personal API tokens with scopes, optional MCP OAuth for clients such as Claude.
- **Web chat and LLM gateway**: talk to a configured model in the browser with
  your servers as tools (see :doc:`howto/web-chat`), or point any agent at the
  OpenAI-compatible gateway with a personal key (see :doc:`howto/llm-gateway`).
- **Terminal application**: :doc:`clients/mcprack-tui` controls an instance from
  the keyboard, chats with models and MCP tools, compares models and runs AI
  agents.
- **AI-agent management**: a selectable ``mcprack-management`` catalog server
  exposes self-service and administrative operations inside the user's aggregate
  endpoint, within the account role.
- **Security for the open internet**: LDAP or local accounts, two-factor
  authentication, login throttling, CSRF and session revocation, a command and
  URL destination policy, an audit trail with an HMAC-signed mirror.
- **Compliance**: documented personal data and retention for GDPR, an SBOM
  procedure and notes on the Cyber Resilience Act.
- **Operations**: Debian packages, a systemd unit, an Apache vhost, Zabbix
  monitoring endpoint, OpenTelemetry, an Ansible collection.

Related projects
----------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Project
     - Purpose
   * - `mcprack <https://github.com/VitexSoftware/mcprack>`_
     - The web application, REST API and ``mcprack`` command line tool
   * - `mcprack-client <https://github.com/VitexSoftware/mcprack-client>`_
     - Shared library of the sync tools
   * - `mcprack-sync-cline <https://github.com/VitexSoftware/mcprack-sync-cline>`_,
       `mcprack-sync-claude <https://github.com/VitexSoftware/mcprack-sync-claude>`_,
       `-cursor <https://github.com/VitexSoftware/mcprack-sync-cursor>`_,
       `-vscode <https://github.com/VitexSoftware/mcprack-sync-vscode>`_,
       `-hermes <https://github.com/VitexSoftware/mcprack-sync-hermes>`_,
       `-omp <https://github.com/VitexSoftware/mcprack-sync-omp>`_,
       `-codex <https://github.com/VitexSoftware/mcprack-sync-codex>`_
     - Keep a client's MCP configuration in sync with mcprack
   * - `mcprack-tui <https://github.com/VitexSoftware/mcprack-tui>`_
     - Terminal application that controls a mcprack instance
   * - `mcprack-ansible-collection <https://github.com/VitexSoftware/mcprack-ansible-collection>`_
     - ``vitexsoftware.mcprack`` Ansible collection
   * - ``mcp-server-*``
     - MCP servers that ship a ``mcprack-mcp-server-*`` companion package —
       see :doc:`servers/index`

Getting Started
---------------

1. :doc:`quickstart` — a running instance and a first server in ten minutes
2. :doc:`install` — installation, the files mcprack uses, upgrading
3. :doc:`clients/sync-cline` — connect the recommended agent, Cline CLI, with the local LLM
4. :doc:`howto/connect-claude-code` — connect Claude Code
5. :doc:`howto/manage-with-ai-agent` — let an AI agent manage mcprack

Contents
--------

.. toctree::
   :maxdepth: 2
   :caption: Getting Started

   what-is-mcprack
   quickstart
   install

.. toctree::
   :maxdepth: 2
   :caption: Core Concepts

   concepts/architecture
   concepts/relay-and-tokens
   concepts/access-control
   concepts/credentials
   concepts/audit
   concepts/comparison-open-webui
   concepts/comparison-hermes-agent

.. toctree::
   :maxdepth: 2
   :caption: How-To Guides

   howto/register-server
   howto/grant-access
   howto/multiple-instances
   howto/connect-claude-code
   howto/connect-other-clients
   howto/connect-multiflexi-llm
   howto/web-chat
   howto/llm-gateway
   howto/training-mode
   howto/skills
   howto/enable-oauth
   howto/manage-with-ai-agent
   howto/verify-config
   howto/change-listen-address
   howto/rotate-secret-key
   howto/monitoring

.. toctree::
   :maxdepth: 2
   :caption: Security

   security/overview
   security/authentication
   security/two-factor
   security/reauthentication
   security/policies
   security/audit-mirror
   security/internet-checklist

.. toctree::
   :maxdepth: 2
   :caption: Compliance

   compliance/gdpr
   compliance/sbom
   compliance/cra

.. toctree::
   :maxdepth: 2
   :caption: Client Tools

   clients/mcprack-client
   clients/sync-cline
   clients/sync-claude
   clients/sync-cursor
   clients/sync-vscode
   clients/sync-codex
   clients/sync-hermes
   clients/sync-omp
   clients/mcprack-tui

.. toctree::
   :maxdepth: 2
   :caption: Automation

   ansible/collection

.. toctree::
   :maxdepth: 2
   :caption: MCP Servers with a Companion

   servers/index
   servers/companion-packages
   servers/abraflexi
   servers/adb
   servers/cc-token-saver
   servers/cnb-cache
   servers/coinbase
   servers/datovka
   servers/email
   servers/facebook
   servers/filesystem
   servers/googleoffice
   servers/grafana
   servers/graylog
   servers/groupoffice
   servers/invokeai
   servers/ipex
   servers/librenms
   servers/linkedin
   servers/magento
   servers/mastodon
   servers/ms-365
   servers/multiflexi
   servers/netbox
   servers/nextcloud
   servers/ollama
   servers/patreon
   servers/pohoda
   servers/raynet
   servers/redmine
   servers/relate
   servers/semaphore
   servers/snipeit
   servers/subreg
   servers/twitter
   servers/wakatime
   servers/warden
   servers/wazuh
   servers/webdriver
   servers/zabbix

.. toctree::
   :maxdepth: 2
   :caption: Reference

   reference/configuration
   reference/cli
   reference/rest-api
   reference/client-formats
   reference/troubleshooting

.. toctree::
   :maxdepth: 2
   :caption: Development

   development/packaging-mcp-servers
   development/contributing
