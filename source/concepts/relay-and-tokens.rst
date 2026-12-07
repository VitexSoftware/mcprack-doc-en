Aggregate endpoint and individual relays
========================================

By default, generated client configurations contain one per-user FastMCP
composition URL. It exposes tools, resources and prompts from the user's
currently selected, enabled and permitted servers. Components are namespaced by
server name.

Pass ``?mode=servers`` on ``/download/<client>``, ``/view/<client>`` and
``GET /api/v1/me/config/{client}``, or ``--per-server`` on
``mcprack user config show|download``, to emit one relay URL per selected
server instead. Each server also has an individual relay URL on its detail card
when the user may access and has selected it.

Aggregate path token (default)
------------------------------

.. code-block:: text

  https://mcprack.example.com/proxy/mcp/aggregate/<token>

The token is signed and scoped to one user. It *is* the credential, so a file
that contains it must be treated like a password. Tokens carry a version:
``mcprack user revoke-tokens`` and account disablement invalidate them.
``PROXY_TOKEN_MAX_AGE_SECONDS`` gives new tokens a lifetime.

The ``claude``, ``cursor``, ``copilot`` and ``vscode`` client formats use this
form.

Aggregate Bearer URL
--------------------

.. code-block:: text

  https://mcprack.example.com/proxy/mcp/aggregate
   Authorization: Bearer <credential>

The credential is one of:

- a **personal API token** with the scope ``proxy:access`` (always available,
  ``PROXY_BEARER_ENABLED=true``), or
- an **OAuth access token** issued by mcprack when ``OAUTH_ENABLED=true``
  (:doc:`../howto/enable-oauth`).

The ``claude-code`` format uses this form: the URL can be committed because it
contains no secret.

Individual server URLs
----------------------

The server detail card shows a permitted, enabled and selected server's URL:

.. code-block:: text

  https://mcprack.example.com/proxy/mcp/<token>/<server_id>
  https://mcprack.example.com/proxy/mcp/<server_id>

The first form uses a signed per-server token; the second uses a Bearer
credential. Both routes recheck the user's current permission and selection.
The composition process also connects to these relays, so backend credentials
remain server-side.

Without a credential the aggregate route answers ``401`` with
``WWW-Authenticate: Bearer``. With OAuth enabled, Protected Resource Metadata is
available at ``/.well-known/oauth-protected-resource/proxy/mcp/aggregate``.

Management endpoint
-------------------

With OAuth enabled, AI clients can use:

.. code-block:: text

  https://mcprack.example.com/mcp/management
   Authorization: Bearer <OAuth management token>

This is a control-plane MCP endpoint. It does not expose tools from the
selected MCP servers; its tools manage mcprack itself. Metadata is available at
``/.well-known/oauth-protected-resource/mcp/management``. Browser session
cookies are intentionally not accepted.

The management scopes are:

- ``mcprack:read`` for the profile, catalog and generated configuration;
- ``mcprack:manage`` for subscriptions and personal configuration;
- ``mcprack:admin:read`` for read-only administrator operations;
- ``mcprack:admin:write`` for administrator mutations.

OAuth scopes never grant administrator status. The authenticated account must
already be an administrator before the corresponding tools appear. See
:doc:`../howto/manage-with-ai-agent`.

API tokens
----------

Users create tokens under *API tokens* or with ``POST /api/v1/tokens``. A token has
a name, scopes and an expiry (90 days unless you ask for another lifetime). Only
its hash is stored; the value is shown once. A token created by another token can
never be more powerful or longer-lived than its creator.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Scope
     - Allows
   * - ``profile:read``
     - Read the user's own profile
   * - ``servers:read``
     - List the servers visible to the user
   * - ``selections:manage``
     - Change the user's server selection
   * - ``overrides:manage``
     - Change the user's credential overrides
   * - ``config:read``
     - Read the user's generated client configuration
   * - ``tokens:manage``
     - Create and revoke tokens
   * - ``proxy:access``
     - Use the aggregate or individual Bearer relay route
   * - ``admin:read`` / ``admin:write``
     - Call the admin REST API (administrators only)
   * - ``*``, or no scope list
     - Unrestricted

These personal token scopes also protect the management endpoint when the MCP
client sends a fixed Bearer token instead of performing OAuth. Choose
``servers:read``, ``selections:manage``, ``overrides:manage`` and ``config:read``
for normal user control, and add the relevant ``admin:*`` scope only for an
administrator.

.. warning::

   A token that reaches the admin API is a credential outside the second factor.
   An administrator who has not yet set up two-factor authentication — or whose
   session needs fresh re-authentication — cannot create one.

Headers that cross the relay
----------------------------

Towards the backend only protocol headers are sent (``Accept``, ``Content-Type``,
``Mcp-Session-Id``, ``Mcp-Protocol-Version``, ``Last-Event-ID``). The caller's own
``Authorization`` and ``Cookie`` are never forwarded; the backend's credential is
added from the server configuration. Towards the client only ``Content-Type``,
``Mcp-Session-Id``, ``Mcp-Protocol-Version``, ``Cache-Control``, ``Retry-After``
and ``Content-Encoding`` are copied back, so a backend cannot set cookies or
authentication challenges on the mcprack origin.
