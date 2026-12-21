mcp-server-snipeit
==================

.. image:: /_static/logos/snipeit.png
   :alt: snipeit logo
   :width: 96px
   :align: right

An MCP server for **Snipe-IT** asset management: assets, licenses, users,
consumables, accessories and related inventory. Companion package:
``mcprack-mcp-server-snipeit``. Binary: ``/usr/bin/mcp-server-snipeit``.

Fork of `jameshgordy/snipeit-mcp <https://github.com/jameshgordy/snipeit-mcp>`_
(MIT), adapted for Debian and mcprack.

.. code-block:: bash

   sudo apt install mcprack-mcp-server-snipeit

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``SNIPEIT_URL``
     - yes
     - Base URL of the Snipe-IT instance (``https://...``)
   * - ``SNIPEIT_TOKEN``
     - yes (stdio)
     - Personal API token (secret store)
   * - ``SNIPEIT_READ_ONLY``
     - no
     - ``true`` (companion default) refuses state-changing tools
   * - ``SNIPEIT_ALLOWED_TOOLS``
     - no
     - Optional comma-separated tool allowlist

Leave ``MCP_TRANSPORT`` at ``stdio`` when used through mcprack. Optional
judgment-backend variables (``JUDGMENT_*``) enable the duplicate-detection tools;
they are unused unless configured.

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-snipeit
   sudo mcprack server edit mcp-server-snipeit \
       --set-env SNIPEIT_URL=https://snipeit.example.com \
       --add-secret-key SNIPEIT_TOKEN --allow-user-override
   sudo mcprack secret set mcp-server-snipeit SNIPEIT_TOKEN

Read-only behaviour: mutating tools stay off until ``SNIPEIT_READ_ONLY=false``.

Tools
-----

About 40 inventory tools covering assets, licenses, users and related records,
plus two optional data-quality tools when a judgment backend is configured.
