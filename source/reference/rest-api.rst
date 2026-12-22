REST API
========

The API lives under ``/api/v1``. The machine-readable description is served at
``/api/v1/openapi.json`` (OpenAPI 3).
A ready-made client of this API for the terminal is :doc:`../clients/mcprack-tui`.

Authentication
--------------

- **Bearer token** — a personal API token: ``Authorization: Bearer mcr_...``. What
  it may do is limited by its scopes (:doc:`../concepts/relay-and-tokens`).
- **Session cookie** — the browser session. State-changing requests then need the
  CSRF token in the ``X-CSRFToken`` header. Administrators with a cookie session
  need two-factor authentication and, for dangerous actions, a fresh confirmation
  (``POST /auth/reauth``, :doc:`../security/reauthentication`).

Answers are JSON: ``{"data": ...}`` (with ``pagination`` for lists) or
``{"error": {"code": ..., "message": ...}}``. Common codes: ``unauthorized`` (401),
``forbidden`` and ``insufficient_scope`` (403), ``reauth_required`` and
``mfa_required`` (403), ``invalid_request`` (400), ``conflict`` (409).

Endpoints for users
-------------------

.. list-table::
   :header-rows: 1
   :widths: 12 38 50

   * - Method
     - Path
     - Purpose
   * - GET
     - ``/me``
     - The current user's profile
   * - GET, POST
     - ``/tokens``
     - List / create API tokens (value shown once; scopes and expiry in the body)
   * - DELETE
     - ``/tokens/{tokenId}``
     - Revoke a token
   * - GET
     - ``/servers``
     - Servers visible to the user
   * - GET
     - ``/me/catalog``
     - Every catalog entry with permission, selection, override and access-request state
   * - GET
     - ``/servers/{serverId}/configuration-schema``
     - Permitted user configuration keys with type, default, choices and required/secret classification; which required keys are still missing
   * - GET, PUT
     - ``/me/selections``
     - The selected servers
   * - POST, DELETE
     - ``/me/selections/{serverId}``
     - Idempotently subscribe / unsubscribe one permitted server
   * - GET
     - ``/me/access-requests``
     - The user's access requests
   * - POST
     - ``/me/access-requests/{serverId}``
     - Request access to a denied server
   * - GET, PUT, DELETE
     - ``/me/overrides/{serverId}``
     - Personal credential overrides (``?reveal=1`` returns the values)
   * - GET
     - ``/me/instances``
     - Your private instances of a server (``?parent_id=``)
   * - POST
     - ``/me/servers/{serverId}/instances``
     - Create an instance
   * - PATCH, DELETE
     - ``/me/instances/{serverId}``
     - Rename / delete an instance
   * - PUT, DELETE
     - ``/me/servers/{serverId}/icon``
     - Set / remove your own icon (JSON ``mimetype``, ``data_base64``)
   * - GET
     - ``/me/config/{client}``
     - Generated configuration: ``claude``, ``claude-code``, ``cursor``, ``vscode``,
       ``copilot``. ``?auth=token|oauth`` selects the header form for ``claude-code``
   * - POST
     - ``/auth/reauth``
     - Confirm password (and code) for administrator actions

Administrator endpoints
-----------------------

.. list-table::
   :header-rows: 1
   :widths: 12 46 42

   * - Method
     - Path
     - Purpose
   * - GET, POST
     - ``/admin/servers``
     - List (``?include_health=1``) / register servers
   * - GET, PUT, DELETE
     - ``/admin/servers/{serverId}``
     - One server (``?reveal_secrets=1`` returns its secrets — audited)
   * - GET
     - ``/admin/instances``
     - List instances of all users (``?user_id=``)
   * - DELETE
     - ``/admin/instances/{serverId}``
     - Delete an instance
   * - GET, POST
     - ``/admin/users``
     - List / create users
   * - GET, PUT, DELETE
     - ``/admin/users/{userId}``
     - One user and their permissions
   * - GET, PUT
     - ``/admin/users/{userId}/selections``
     - A user's selection
   * - GET, PUT, DELETE
     - ``/admin/users/{userId}/overrides/{serverId}``
     - A user's override
   * - GET
     - ``/admin/users/{userId}/config/{client}``
     - A user's generated configuration
   * - POST
     - ``/admin/users/{userId}/mfa-reset``
     - Switch off two-factor authentication
   * - POST
     - ``/admin/users/{userId}/revoke-tokens``
     - Revoke all programmatic credentials
   * - POST
     - ``/admin/users/{userId}/apply-template``
     - Apply a template
   * - GET, POST
     - ``/admin/templates``
     - List / create templates
   * - GET, PUT, DELETE
     - ``/admin/templates/{templateId}``
     - One template
   * - GET
     - ``/admin/access-requests``
     - Pending requests (or filter with ``?status=approved|denied|all``)
   * - POST
     - ``/admin/access-requests/{userId}/{serverId}/{decision}``
     - ``approve`` or ``deny`` an access request
   * - GET
     - ``/audit-log``
     - The audit trail (filterable)

A token needs ``admin:read`` for GET and ``admin:write`` for everything else.

Management MCP endpoint
-----------------------

``/mcp/management`` is an OAuth/Bearer-protected MCP endpoint, separate from
``/proxy/mcp``. It exposes the operations above as annotated agent tools. It does
not accept a browser session cookie. Tools are filtered by account role and token
scope, and their mutations dispatch through the same REST handlers shown here.
See :doc:`../howto/manage-with-ai-agent`.

Example
-------

.. code-block:: bash

   TOKEN=mcr_...
   curl -s -H "Authorization: Bearer $TOKEN" https://mcprack.example.com/api/v1/servers
   curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
        -d '{"name": "ci", "scopes": ["proxy:access"], "expires_in_days": 30}' \
        https://mcprack.example.com/api/v1/tokens
