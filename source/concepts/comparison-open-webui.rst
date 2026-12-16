Comparison with Open WebUI
==========================

`Open WebUI <https://openwebui.com/>`_ is a self-hosted **chat platform**: a web
interface for end users with models, knowledge bases (RAG) and tools, which
connects to MCP servers as a client. **mcprack** is an **MCP and LLM gateway
with a catalog**: it serves agents and development environments (Cline, Claude
Code, Cursor, VS Code, Hermes), and the web chat is only one of its clients.
The two products overlap in chat, LLM gateway, access control and MCP, but they
start from opposite ends.

The comparison reflects the state in December 2026 (Open WebUI v0.13.4).

Comparison table
----------------

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Area
     - mcprack
     - Open WebUI
   * - Main purpose
     - Central gateway to MCP servers and models for various clients
     - Chat with models for end users
   * - License
     - MIT (OSI approved)
     - Open WebUI License. Code up to v0.6.5 is BSD-3-Clause; from v0.6.6 the
       Open WebUI branding may not be removed unless the deployment has at most
       50 users in 30 days, or has written permission or an enterprise license.
       It is not an OSI-approved license.
   * - Deployment
     - ``.deb`` packages, systemd, Apache, Ansible collection; also pip
     - Docker (recommended), pip, Helm for Kubernetes
   * - MCP transports
     - stdio and network servers; a stdio process is started on demand for each
       (user, server) pair and is reachable over HTTP
     - Natively Streamable HTTP only; stdio and SSE servers go through the
       separate ``mcpo`` proxy as OpenAPI tools
   * - Aggregation
     - One aggregate URL per user, plus named presets
     - Individual connections added by an administrator
   * - Backend credentials
     - Vaultwarden or encrypted store, per-user override, injected only when the
       server is started
     - Settings per connection (header, Bearer, OAuth), placeholders such as
       ``{{USER_ID}}``
   * - Tool access control
     - Per-user permissions for servers, server groups, access requests, command
       and URL policies
     - Grants on tools and models for users and groups, function name filter
   * - Tool call approval in chat
     - Run or Deny; a permanent approval is bound to a fingerprint of the tool;
       tools with ``destructiveHint`` cannot be approved permanently
     - Optional per-call approval
   * - External clients
     - Generated secret-free configurations and ``mcprack-sync-*`` tools
     - Its own OpenAI-compatible API (``/api/v1/chat/completions``), one key per
       account
   * - LLM gateway
     - ``/llm/v1``, personal keys, model grants, ledger of tokens **and cost**,
       optionally OpenRouter with a margin
     - Connections to Ollama and OpenAI-compatible APIs, token analytics per
       user and model; monetary cost is not tracked
   * - User authentication
     - Local accounts, LDAP/AD, TOTP, MCP OAuth (DCR, PKCE)
     - OAuth/OIDC, LDAP, SCIM 2.0, trusted header from a reverse proxy
   * - Audit and monitoring
     - Audit log with an HMAC-signed mirror, OpenTelemetry, Zabbix
     - Optional audit log (``AUDIT_LOG_LEVEL``), OpenTelemetry
   * - RAG and knowledge bases
     - None; can be added as an MCP server
     - Built in
   * - Community and chat maturity
     - Small project, simple chat
     - Large community, polished user interface

Where Open WebUI is stronger
----------------------------

- **Chat as the main product**: polished interface, model management and
  extensions written in Python (Tools, Functions, Pipelines).
- **Knowledge bases and RAG** without additional components.
- **Corporate identity integration**: OIDC and SCIM.
- **Community and ecosystem** of ready-made extensions.
- **Quick start** with a single Docker container.

Where mcprack is stronger
-------------------------

- **A gateway for agents and IDEs**, not just for chat: each user gets one MCP
  URL and a ready-made configuration for their client.
- **stdio servers without an additional proxy**, with a separate instance for
  each user.
- **Credentials never leave the server** and can differ per user
  (:doc:`credentials`).
- **Cost accounting** for models, not only token counts
  (:doc:`../howto/llm-gateway`).
- **Tamper-evident audit** (:doc:`../security/audit-mirror`).
- **MIT license** with no branding restrictions.
- **Operations on Debian** with packages and Ansible, plus GDPR and CRA
  documentation.

Positioning
-----------

mcprack is the layer **under the clients**; Open WebUI is one possible client.
Where users mainly chat and need RAG, Open WebUI fits better. Where agents need
controlled access to company systems, mcprack fits better. The products are not
mutually exclusive: the mcprack aggregate endpoint uses Streamable HTTP, which
Open WebUI supports natively. We have not yet verified this connection in
practice.

mcprack's own web chat is described in :doc:`../howto/web-chat`.

Sources
-------

Information about Open WebUI comes from its public documentation, not from our
own testing:

- `License <https://docs.openwebui.com/license>`_
- `MCP support <https://docs.openwebui.com/features/tools/mcp>`_
- `Authentication and access <https://docs.openwebui.com/features/authentication-access/>`_
- `API keys <https://docs.openwebui.com/features/authentication-access/api-keys>`_
- `Usage analytics <https://docs.openwebui.com/features/analytics/>`_
- `Hardening and audit log <https://docs.openwebui.com/getting-started/advanced-topics/hardening>`_
- `Installation <https://docs.openwebui.com/getting-started/quick-start>`_
