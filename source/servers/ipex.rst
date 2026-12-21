mcp-server-ipex
===============

.. image:: /_static/logos/ipex.png
   :alt: ipex logo
   :width: 96px
   :align: right

An MCP server for the **IPEX** B2B VoIP/mobile API: customers, numbers, calls and
invoices. Companion package: ``mcprack-mcp-server-ipex``. Binary:
``/usr/bin/mcp-server-ipex``.

.. code-block:: bash

   sudo apt install mcprack-mcp-server-ipex

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``IPEX_LOGIN``
     - yes
     - REST API user name
   * - ``IPEX_PASSWORD``
     - yes
     - REST API password (secret store)
   * - ``IPEX_URL``
     - no
     - API base URL
   * - ``IPEX_VERIFY_SSL``
     - no
     - Verify the server TLS certificate
   * - ``IPEX_READ_ONLY``
     - no
     - ``true`` (companion default) hides credit, SMS and customer updates
   * - ``IPEX_MAX_RESPONSE_CHARS``
     - no
     - Truncate long tool answers

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-ipex
   sudo mcprack server edit mcp-server-ipex \
       --set-env IPEX_LOGIN=api-user \
       --add-secret-key IPEX_PASSWORD --allow-user-override
   sudo mcprack secret set mcp-server-ipex IPEX_PASSWORD

Read-only behaviour: mutating tools stay off until ``IPEX_READ_ONLY=false``.

Tools
-----

Customer, number, call and invoice queries; write tools (credit, SMS, customer
updates) require turning read-only off.
