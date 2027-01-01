Managing mcprack with an AI agent
=================================

mcprack provides ``mcprack-management`` as a built-in catalog server. An
administrator can permit or deny it like any other server. A permitted user
selects it in *MCP servers*; its tools then appear in that user's aggregate URL
under the ``mcprack-management`` namespace.

The implementation endpoint is ``/mcp/management``. The aggregate reaches it
through the selected server's ordinary per-user relay, and the tools run as that
user. Browser cookies are not accepted by the standalone endpoint.

Enable OAuth
------------

Set a public HTTPS address and enable the built-in OAuth server:

.. code-block:: bash

   # /etc/mcprack/env
   OAUTH_ENABLED=true
   PUBLIC_BASE_URL=https://mcprack.example.com

Restart mcprack after changing the file. A current AI client discovers the
protected resource metadata at:

.. code-block:: text

   https://mcprack.example.com/.well-known/oauth-protected-resource/mcp/management

The standalone URL, if a client connects to the control endpoint directly
instead of through the aggregate, is:

.. code-block:: text

   https://mcprack.example.com/mcp/management

When OAuth is enabled, mcprack creates the built-in ``mcprack-management``
catalog entry if it does not already exist. New accounts get it ready to use
(see below); any other account needs an administrator permission row in
strict-permission mode and has to select it like other servers. It is not added
as a separate entry to every generated configuration.

Every new account, administrators included, has the server subscribed and a
private group **MCPRack** containing it: connect the agent to the group URL on
the *Server groups* page. A server the agent subscribes to appears at that URL
once the agent also adds it to the group. Accounts created before this feature
get the group with ``sudo mcprack user starter-group --all``; an account that
was explicitly denied the server is skipped.

Requested scopes
----------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Scope
     - Available tools
   * - ``mcprack:read``
     - Read the profile, catalog, subscriptions and generated client
       configurations
   * - ``mcprack:manage``
     - Also change subscriptions and personal server configuration
   * - ``mcprack:admin:read``
     - Also read administrator data if the account is an administrator
   * - ``mcprack:admin:write``
     - Also mutate administrator data if the account is an administrator

Inside the aggregate, the relay derives available tools from the authenticated
account's role. A direct connection to ``/mcp/management`` is additionally
limited by these OAuth scopes. They never elevate the account; an ordinary user
does not receive administrator tools even if the client requests them.

User tools
----------

A user can ask an agent to:

- list the catalog with permission, subscription and override state;
- subscribe to or unsubscribe from a permitted MCP server;
- request access to a denied server;
- inspect the server's allowed configuration keys;
- replace or reset personal server configuration;
- generate the configuration for an AI client.

Configuration reads return key names and secret classification, not values.
Tools that replace a complete configuration include ``secret_keys`` so a
credential that is already secret cannot be accidentally moved into plaintext.
The setting operation validates names against the server's environment policy.

Administrator tools
-------------------

Administrators receive tools for:

- server registration, update, deletion and read-only health data;
- user creation, update and deletion;
- permissions, selections and per-user configuration;
- approval or denial of access requests;
- configuration templates;
- token revocation and MFA reset;
- audit-log access.

Every administrator operation still goes through the same REST API handlers as
the web interface. ACL checks, endpoint and command policies, demo-mode
restrictions, secret storage and audit recording therefore apply equally to an
agent.

Tools that can register a command, change an account or grant authority are
marked destructive. Instruct the agent to ask for confirmation before calling
them. A bearer token is a credential in its own right and is not asked for a
fresh password on every tool call. Keep administrator tokens short-lived and
grant only the scopes the agent needs.

Using a personal API token
--------------------------

For a client that cannot perform the OAuth flow, create an expiring personal
API token with the required REST scopes and add it as the endpoint's
``Authorization: Bearer`` header. Typical user scopes are ``servers:read``,
``selections:manage``, ``overrides:manage`` and ``config:read``. The equivalent
administrator token also needs ``admin:read`` and/or ``admin:write``.

Do not commit this token. Prefer OAuth and never put an unrestricted
administrator token in a shared project configuration.

Troubleshooting
---------------

- ``401 invalid_token`` — the header is missing, or the token is revoked,
  expired or does not contain a management scope.
- ``Administrator privileges are required`` — the authenticated account is
  not an administrator.
- ``The bearer token lacks the scope required for this tool`` — mint a new
  token or approve a broader OAuth scope.
- A tool does not appear in ``tools/list`` — the endpoint intentionally hides
  tools outside the user's role and scopes.
- ``demo_mode`` — the public demo blocks server, account and credential changes
  even through the management endpoint.
