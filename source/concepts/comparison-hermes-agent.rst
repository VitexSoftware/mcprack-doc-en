Comparison with Hermes Agent
============================

`Hermes Agent <https://hermesagent.com/>`_ is an open-source **autonomous AI
agent** from Nous Research: a personal agent with a learning loop (memory,
skills), a terminal interface, a desktop app and a gateway to more than twenty
messaging platforms. **mcprack** is an **MCP and LLM gateway with a catalog**
for organizations: it does not reason or act on its own, it gives agents and
developers governed access to MCP servers and models.

The two products are not competitors; they sit at different layers. Hermes
Agent is a client that decides what to do, mcprack is the infrastructure
underneath that decides what the client may reach.

The comparison reflects the state in December 2026 (mcprack 1.11, Hermes Agent
v0.19.0).

Comparison table
----------------

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Area
     - mcprack
     - Hermes Agent
   * - Main purpose
     - Central MCP and LLM gateway, server catalog and client configuration
       portal for an organization
     - General-purpose autonomous agent that works for one person
   * - Category
     - Infrastructure and control plane; an administrator deploys it
     - Agent and client; a user installs it on a laptop, a VPS or serverless
       infrastructure
   * - License
     - MIT (OSI approved)
     - MIT (OSI approved)
   * - Implementation
     - Python (Flask, SQLAlchemy, FastMCP), ``.deb`` package, pip
     - Python (``hermes-agent`` on PyPI, Python 3.11 to 3.13), installer
       script, desktop app
   * - Deployment
     - Debian/Ubuntu package with systemd and Apache, Ansible collection;
       intranet or internet
     - CLI or desktop app on a workstation, a VPS, a GPU cluster or a
       serverless backend (Modal, Daytona); terminal backends also include
       Docker, SSH and Vercel Sandbox
   * - Users
     - Multiple users and teams with per-user permissions, groups and access
       requests
     - One person per agent; multiple named agents and subagents share that
       person's setup, there is no per-user access control
   * - MCP role
     - Gateway and catalog: relays MCP servers (stdio or HTTP), one aggregate
       endpoint per user, per-user proxy processes
     - MCP client: connects to stdio and HTTP servers, discovers their tools
       and registers them as ``mcp_<server>_<tool>``
   * - MCP configuration
     - Generates secret-free configs for Cline, Claude Code/Desktop, Cursor,
       VS Code/Copilot and Hermes Agent; sync tools keep them up to date
     - Reads its own ``~/.hermes/config.yaml``; per-server include/exclude
       filters and OAuth or bearer-token authentication
   * - Credentials
     - Stored once by an administrator in Vaultwarden or an encrypted local
       store, injected at request time, never part of a client config; per-user
       overrides are possible
     - Environment variables in ``~/.hermes/.env`` or in the config, with
       filtering of the inherited environment for stdio servers
   * - Model access
     - OpenAI-compatible ``/llm/v1`` gateway with personal keys, per-user model
       grants, usage and cost ledger, optional OpenRouter with a margin, web
       chat with tool approval
     - Connects directly to Nous Portal, OpenRouter, OpenAI or any compatible
       endpoint; ``hermes model`` switches the model, there is no central
       gateway or cost accounting
   * - Memory and learning
     - None; it remembers nothing about the conversation
     - Agent-curated memory, autonomous skill creation and improvement,
       cross-session search, user modeling
   * - Tools
     - Whatever MCP servers the catalog offers, plus a built-in management MCP
       server for agents
     - 60+ built-in tools, portable skills (agentskills.io), MCP servers,
       subagents, programmatic tool calling
   * - Interface
     - Web UI, REST API, ``mcprack`` CLI, web chat
     - Terminal UI, desktop app, more than twenty messaging platforms, voice
       mode
   * - Access control
     - Per-user server permissions, server groups, access requests, command
       and URL policies, two-factor authentication, scoped API tokens, MCP
       OAuth
     - Command approval and container isolation for the agent's own actions;
       no multi-user role model
   * - Audit and monitoring
     - Audit log with an HMAC-signed mirror, OpenTelemetry, Zabbix
     - Session history and trajectories for research and training; no
       tamper-evident audit trail across users
   * - Community
     - Small project with a focused scope
     - Fast-moving open-source agent with a large following

Where Hermes Agent is stronger
------------------------------

- **Acting autonomously**: it plans, runs commands, writes code and finishes
  tasks; mcprack only transports tools.
- **Learning across sessions**: memory, skills that improve during use and
  user modeling have no counterpart in mcprack.
- **Living where the user is**: Telegram, Discord, Slack, WhatsApp, Signal and
  many other platforms, plus voice mode.
- **Running anywhere**: serverless backends that hibernate when idle make it
  cheap to keep an agent available.
- **Parallel work**: subagents and programmatic tool calling collapse
  multi-step pipelines into single turns.
- **Model freedom**: any provider works without a gateway in between.

Where mcprack is stronger
-------------------------

- **Central governance**: one place where an administrator registers servers,
  grants access and revokes it for many users.
- **Credentials never reach the client**: secrets stay in Vaultwarden or an
  encrypted store and are injected only when a backend starts
  (:doc:`credentials`).
- **stdio servers without an extra proxy**, with an isolated instance for
  every (user, server) pair.
- **One aggregate endpoint** with namespaced tools, resources and prompts, plus
  named presets and per-server mode.
- **Access control for an organization**: LDAP/AD, two-factor authentication,
  fresh re-authentication, scoped tokens and MCP OAuth
  (:doc:`access-control`).
- **Auditability**: an append-only audit trail with an HMAC-signed mirror
  (:doc:`../security/audit-mirror`).
- **Cost accounting** for models, not only token counts
  (:doc:`../howto/llm-gateway`).
- **Operations on Debian** with packages, systemd, Apache and Ansible, plus
  GDPR and CRA documentation.

Using them together
-------------------

The products complement each other, and mcprack already treats Hermes Agent as
a first-class client. On a machine where Hermes runs, a user can point it at
mcprack instead of configuring every MCP server and every model locally:

- **MCP**: the generated Hermes config contains a secret-free ``mcp_servers``
  block for ``~/.hermes/config.yaml`` with one aggregate URL and
  ``Authorization: Bearer ${MCPRACK_TOKEN}`` read from ``~/.hermes/.env`` (with
  OAuth enabled the header is omitted and Hermes authenticates through OAuth).
  Hermes then sees every subscribed server's tools through one connection,
  while mcprack enforces permissions and injects credentials.
- **Models**: when the LLM gateway is on, the config adds a ``providers.mcprack``
  entry pointing at ``/llm/v1``, so Hermes discovers the models mcprack offers
  and its calls appear in the usage ledger under ``X-MCPRack-Client:
  hermes-agent``.

In short: Hermes Agent is the agent, mcprack is the governed access layer for
its tools and models. A single user outside an organization does not need
mcprack; an organization that wants several people to use agents against
company systems should not hand out credentials and server URLs without it.

Sources
-------

Information about Hermes Agent comes from its public documentation, not from our
own testing:

- `Hermes Agent documentation <https://hermesagent.com/docs>`_
- `MCP in Hermes Agent <https://hermesagent.com/docs/user-guide/features/mcp>`_
- `Hermes Agent on GitHub <https://github.com/NousResearch/hermes-agent>`_
- `hermes-agent on PyPI <https://pypi.org/project/hermes-agent/>`_
