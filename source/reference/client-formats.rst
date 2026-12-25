Client configuration formats
============================

``GET /api/v1/me/config/{client}``, ``/download/{client}`` and ``/view/{client}``
render a client configuration. By default they emit one aggregate MCP endpoint
named ``mcprack`` that exposes the user's enabled, permitted and selected
servers under namespaces. Add ``?mode=servers`` (or CLI ``--per-server``) to
list one relay URL per selected server instead.

When OAuth is enabled, mcprack registers ``mcprack-management`` as a catalog
server. If the administrator permits it and the user selects it, the aggregate
mounts its tools under that namespace. It is not added as a separate URL to
every generated configuration; the ordinary aggregate URL remains the only
entry needed by the client.

.. list-table::
   :header-rows: 1
   :widths: 16 20 24 40

   * - Format
     - File
     - Top-level key
     - Credential
   * - ``claude``
     - ``claude_desktop_config.json``
     - ``mcpServers``
     - Signed token in the URL path
   * - ``claude-code``
     - ``.mcp.json``
     - ``mcpServers``
     - ``Authorization: Bearer ${MCPRACK_TOKEN}`` (none with OAuth)
   * - ``cursor``
     - ``mcp.json``
     - ``mcpServers``
     - Signed token in the URL path
   * - ``codex``
     - ``~/.codex/config.toml``
     - ``mcp_servers`` (TOML)
     - ``bearer_token_env_var = "MCPRACK_TOKEN"`` (value in ``~/.codex/.env``;
       none with OAuth: ``codex mcp login <name>``)
   * - ``hermes``
     - ``~/.hermes/config.yaml``
     - ``mcp_servers``
     - ``Authorization: Bearer ${MCPRACK_TOKEN}`` (value in ``~/.hermes/.env``;
       none with OAuth: ``hermes mcp login <name>``)
   * - ``vscode``, ``copilot``
     - ``mcp.json``
     - ``servers``
     - Signed token in the URL path

Aggregate example (default):

.. code-block:: json

  { "type": "http", "url": "https://mcprack.example.com/proxy/mcp/aggregate/<token>" }

Per-server example (``?mode=servers``):

.. code-block:: json

  {
    "mcpServers": {
      "zabbix": {
        "type": "http",
        "url": "https://mcprack.example.com/proxy/mcp/<token>/<server_id>"
      }
    }
  }

mcprack always renders a server as a network entry with its relay URL, whatever the
backend's real transport is: clients never receive a command to run. (A local
``stdio`` entry with ``command`` and ``args`` appears only as a defensive fallback
for a server that has neither a relay URL nor a ``PUBLIC_BASE_URL`` to build it
from; the sync tools refuse such entries.)

.. warning::

   Files in the path-token formats contain a credential. Do not commit them. For a
   file you can commit, use ``claude-code``.
