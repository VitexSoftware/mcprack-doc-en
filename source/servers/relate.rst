mcp-server-relate
=================

An MCP server for an embedded **Relate** Cypher property graph database. Companion
package: ``mcprack-mcp-server-relate``. Binary: ``/usr/bin/mcp-server-relate``.

Fork of `relatedb/relate <https://github.com/relatedb/relate>`_.

.. code-block:: bash

   sudo apt install mcprack-mcp-server-relate

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``MCP_SERVER_RELATE_DATABASE``
     - no
     - Database directory (default ``$XDG_DATA_HOME/relate/mcp``)
   * - ``MCP_SERVER_RELATE_READ_ONLY``
     - no
     - ``true`` (companion default) opens the store read-only

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-relate
   sudo mcprack server edit mcp-server-relate \
       --set-env MCP_SERVER_RELATE_DATABASE=/var/lib/relate/mcp

Read-only behaviour: companion sets ``MCP_SERVER_RELATE_READ_ONLY=true``.

Tools
-----

Cypher query and graph-management tools against the configured Relate database
directory. Writes require ``MCP_SERVER_RELATE_READ_ONLY=false``.
