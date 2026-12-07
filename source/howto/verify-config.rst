Verifying a configuration
=========================

.. code-block:: bash

   sudo mcprack user config verify USERNAME [CLIENT]

``CLIENT`` defaults to ``claude-code``. By default the command checks the user's
aggregate endpoint, doing what an MCP client will do:

1. ``initialize`` (asking for protocol 2025-06-18),
2. ``notifications/initialized``,
3. ``tools/list``.

and prints one line per server:

.. code-block:: text

   OK    mcprack: 12 tool(s), protocol 2025-06-18, 1.4s
   All 1 server(s) verified.

The exit status is 0 only if every server answered with tools. The probe goes
through the same path as a real client — the reverse proxy and TLS, authentication,
the relay and the MCP server behind it — so a green result is meaningful.

Options
-------

``--base-url URL``
   Probe another origin with the same paths, for example ``http://127.0.0.1:8912``
   to test mcprack itself without the reverse proxy and find which hop breaks.

``--server NAME``
   Check only this selected server through its individual relay (repeatable)
   instead of checking the aggregate endpoint. The user must be permitted to use
   and subscribed to that server.

``--timeout SECONDS``
   Per-endpoint limit; a cold start takes a while. Default 60.

``--insecure``
   Allow sending the credential over plain ``http`` to a non-loopback host.

Credentials during the check
----------------------------

For the ``claude-code`` format the command creates a token with the scope
``proxy:access`` valid for 15 minutes, uses it, and removes it (also when the
check fails). The creation is audited. The other formats carry the credential in
the URL, so no token is created.

The credential — the Authorization header or the path token in the URL — is only
sent over ``https`` or to loopback; redirects are never followed with it.

The stand-alone probe
---------------------

``mcprack-mcp-probe`` checks any MCP HTTP endpoint when you only have a URL:

.. code-block:: bash

   mcprack-mcp-probe https://mcprack.example.com/proxy/mcp/aggregate/<token>
   MCPRACK_TOKEN=... mcprack-mcp-probe --bearer --tools https://mcprack.example.com/proxy/mcp/aggregate
   mcprack-mcp-probe --call list_dir --args '{"path": "."}' URL

``--bearer`` reads the token from ``MCPRACK_TOKEN`` (never from the command line).

.. _verify-with-curl:

Checking by hand with curl
--------------------------

On a machine without the mcprack tools you can run the same exchange with
``curl``. A ``tools/list`` on its own is refused: the aggregate needs the session
that ``initialize`` opens. ``MCPRACK_TOKEN`` is a token with the scope
``proxy:access``, or an OAuth access token.

.. code-block:: bash

   URL=https://mcprack.example.com/proxy/mcp/aggregate
   H=(-H 'Content-Type: application/json'
      -H 'Accept: application/json, text/event-stream'
      -H "Authorization: Bearer $MCPRACK_TOKEN")

   # 1. initialize; keep the session identifier from the response headers
   SID=$(curl -sS -D - -o /dev/null -X POST "$URL" "${H[@]}" \
     -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}' \
     | tr -d '\r' | awk 'tolower($1) == "mcp-session-id:" {print $2}')
   H+=(-H "Mcp-Session-Id: $SID" -H 'Mcp-Protocol-Version: 2025-06-18')

   # 2. notifications/initialized (answers with an empty body)
   curl -sS -X POST "$URL" "${H[@]}" \
     -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'

   # 3. tools/list
   curl -sS -w '\nHTTP %{http_code}\n' -X POST "$URL" "${H[@]}" \
     -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

The answer can be an event stream; the JSON is then on the ``data:`` line. If
``SID`` is empty, repeat step 1 with ``-i`` instead of ``-D - -o /dev/null`` to see
the error.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Answer
     - Meaning
   * - ``400`` "Missing session ID"
     - ``initialize`` failed or ``Mcp-Session-Id`` was not sent
   * - ``401``
     - The token is missing, expired, revoked or lacks the scope
   * - ``403``
     - The user has no server that is selected, enabled and permitted
   * - ``200`` with ``"tools":[]``
     - No server contributed a tool (:ref:`troubleshooting-no-tools`)

.. note::

   ``curl`` gets the token as a command-line argument, so other users of the
   machine can see it in the process list. On a shared machine use
   ``mcprack-mcp-probe --bearer``.
