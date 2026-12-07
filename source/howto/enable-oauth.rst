Enabling MCP OAuth
==================

With OAuth, MCP clients such as Claude sign in themselves and hold revocable
Bearer tokens instead of a secret in a URL.

.. code-block:: bash

   # /etc/mcprack/env
   OAUTH_ENABLED=true
   PUBLIC_BASE_URL=https://mcprack.example.com

mcprack then serves the discovery documents (``/.well-known/oauth-protected-resource``,
``/.well-known/oauth-authorization-server``) and the endpoints ``/oauth/authorize``,
``/oauth/token``, ``/oauth/register`` and ``/oauth/revoke``. Generated configs use
``/proxy/mcp/aggregate``; it answers ``401`` with a challenge pointing to
``/.well-known/oauth-protected-resource/proxy/mcp/aggregate``. Individual server
cards use ``/proxy/mcp/<server_id>``. Path-token URLs keep working.

OAuth also protects the management endpoint ``/mcp/management``. Its protected
resource metadata is at
``/.well-known/oauth-protected-resource/mcp/management``. With OAuth enabled,
mcprack also creates the built-in ``mcprack-management`` catalog server. It
follows ordinary permission and selection rules and appears in the aggregate
only after the user selects it. The authorization server advertises these
additional scopes:

- ``mcprack:read``;
- ``mcprack:manage``;
- ``mcprack:admin:read``;
- ``mcprack:admin:write``.

Clients that use only the regular relay continue to request ``mcp``. A control
client requests the management scopes it needs. The account must still be an
administrator before administrator tools are made available. Generated
configurations do not include a separate management URL automatically. Select
``mcprack-management`` in the catalog to expose its tools through the aggregate.
See :doc:`manage-with-ai-agent`.

Redirect policy
---------------

Dynamic client registration is open (the MCP specification allows it), so the
redirect addresses a client may register are limited:

- loopback addresses (``http://127.0.0.1:port/...``, ``localhost``),
- ``https://`` addresses of hosts in ``OAUTH_ALLOWED_REDIRECT_HOSTS`` (default
  ``claude.ai,claude.com``; ``*.example.com`` is allowed),
- addresses starting with a prefix in ``OAUTH_ALLOWED_REDIRECT_PREFIXES``
  (custom schemes of desktop applications).

The consent page shows the user exactly where the authorization code will be sent.

Tokens and limits
-----------------

- Access tokens last ``OAUTH_ACCESS_TOKEN_EXPIRES`` seconds (default 3600),
  refresh tokens ``OAUTH_REFRESH_TOKEN_EXPIRES`` (30 days). Tokens are stored as
  hashes.
- At most ``OAUTH_MAX_CLIENTS`` (500) clients are kept. Unused clients are removed
  after ``OAUTH_UNUSED_CLIENT_TTL_HOURS`` (24) and may be evicted to make room, but
  never one registered in the last ``OAUTH_CLIENT_MIN_AGE_SECONDS`` (15 minutes)
  or one with a pending authorization.
- Registration is rate limited per client address (per ``/64`` for IPv6):
  ``OAUTH_REGISTER_RATE_LIMIT``. A coordinated flood from many addresses can still
  fill the client table; restrict ``/oauth/register`` at the reverse proxy if that
  matters.
- Consent, client registration and token issue are audited. The consent page
  explicitly identifies management-capable scopes.

``mcprack user revoke-tokens USER`` revokes OAuth tokens too.

Connector says it "couldn't register"
--------------------------------------

A hosted client such as claude.ai keeps the client ID it registered. If the
server no longer has that client (its owner was deleted, the database was
reset, or the unused client was cleaned up after its tokens disappeared),
refreshing fails and reconnecting can end with "Couldn't register with … sign-in
service" without the client even calling ``/oauth/register``. Remove the
connector and add it again with the same URL, leaving the OAuth client ID empty,
so the client registers again from scratch.

The audit log shows what happened: a refused token request is recorded as
``oauth_token_issued`` with result ``error`` and the OAuth error code (e.g.
``invalid_client``), and every client the cleanup removes is recorded as
``oauth_client_removed`` with its name and redirect host.
