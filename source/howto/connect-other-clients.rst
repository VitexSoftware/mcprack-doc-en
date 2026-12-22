Connecting other clients
========================

.. list-table::
   :header-rows: 1
   :widths: 20 30 50

   * - Client
     - Format name
     - Where the file goes
   * - Claude Desktop
     - ``claude``
     - Linux ``~/.config/Claude/claude_desktop_config.json``
   * - Claude Code
     - ``claude-code``
     - ``.mcp.json`` in a project, or ``claude mcp add`` (:doc:`connect-claude-code`)
   * - Cursor
     - ``cursor``
     - Linux ``~/.config/Cursor/User/mcp.json`` (or ``~/.cursor/mcp.json`` if that exists)
   * - VS Code / GitHub Copilot
     - ``vscode`` (alias ``copilot``)
     - Linux ``~/.config/Code/User/mcp.json`` (the user profile)

The client configuration page
-----------------------------

On *Client configuration* (``/client-config``) you pick the application you
want to use mcprack in. Type to filter the list; the recommended client is
marked with a star. The *Automatic* tab shows the commands that install a sync
tool, which then keeps your servers up to date.

.. figure:: /_static/screenshots/client-config.png
   :alt: Client configuration: application picker and automatic setup
   :width: 100%

   Picking an application and automatic setup

The *Manual* tab holds a ready configuration to copy or download.

.. figure:: /_static/screenshots/client-config-manual.png
   :alt: Client configuration: manual setup
   :width: 100%

   Manual setup

Download
--------

A client configuration has one entry (and relay URL) per selected server that
the user has enabled and is permitted to use. To expose several servers under
one URL, create a server group (see below).

The same configuration is available from the API and the command line:

.. code-block:: bash

   curl -H "Authorization: Bearer $TOKEN" \
        https://mcprack.example.com/api/v1/me/config/cursor
   sudo mcprack user config download alice vscode --out mcp.json

``user config download`` creates the file with mode ``0600``.

.. warning::

  The ``claude``, ``cursor``, ``copilot`` and ``vscode`` formats carry a signed
  user token in the URL. The file is a credential: do not commit it.

Server groups as separate endpoints
-----------------------------------

A small local model or
an unattended agent with one job works better with a few servers, so each
**server group** (*Servers → Groups*) is an aggregate endpoint with a single URL:

.. code-block:: text

   /proxy/mcp/aggregate/p/<group id>            # Authorization: Bearer
   /proxy/mcp/aggregate/<token>/p/<group id>    # signed path token

It serves the group's servers that you may use (disabled or forbidden ones are
left out; none usable → ``403``) and never changes your subscription. A group
owned by someone else works when it is shared with you or with everybody. Administrators manage groups of any
user with ``mcprack user preset list|set|delete``.

MultiFlexi jobs
---------------

The MultiFlexi **MCPRack LLM Agent** application uses the aggregate URL without
a configuration file. See :doc:`connect-multiflexi-llm`.

Keep it in sync
---------------

Instead of downloading by hand, run a sync tool: :doc:`../clients/sync-claude`,
:doc:`../clients/sync-cursor`, :doc:`../clients/sync-vscode`.

Claude Desktop remote servers
-----------------------------

Whether Claude Desktop accepts a remote ``url`` entry in
``claude_desktop_config.json`` depends on its version; on versions that do not,
add the aggregate server in the application's connector dialog. To connect an
individual MCP server instead, open its detail card and copy its permitted relay
URL.
