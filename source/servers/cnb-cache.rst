mcp-server-cnb-cache
====================

.. image:: /_static/logos/cnb-cache.png
   :alt: cnb-cache logo
   :width: 96px
   :align: right

An MCP server for **Czech National Bank** exchange rates, conversions and history
from a `cnb-cache <https://github.com/Spoje-NET/CNB-Cache>`_ instance. Companion
package: ``mcprack-mcp-server-cnb-cache``. Binary: ``/usr/bin/mcp-server-cnb-cache``.

All tools are read-only.

.. code-block:: bash

   sudo apt install mcprack-mcp-server-cnb-cache

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``CNB_CACHE_URL``
     - yes
     - Base URL of the cnb-cache web interface
   * - ``CNB_CACHE_TIMEOUT``
     - no
     - Request timeout in seconds
   * - ``CNB_CACHE_READ_ONLY``
     - no
     - Accepted for uniformity; all tools are already read-only

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-cnb-cache
   sudo mcprack server edit mcp-server-cnb-cache \
       --set-env CNB_CACHE_URL=https://cnb-cache.example.com

Tools
-----

Exchange-rate lookup, currency conversion and historical series against the
configured cnb-cache instance.
