mcp-server-facebook
===================

.. image:: /_static/logos/facebook.png
   :alt: facebook logo
   :width: 96px
   :align: right

An MCP server for a **Facebook Page**: posts, comments, scheduling and Messenger
replies. Companion package: ``mcprack-mcp-server-facebook``. Binary:
``/usr/bin/mcp-server-facebook``.

Fork of `HagaiHen/facebook-mcp-server
<https://github.com/HagaiHen/facebook-mcp-server>`_ (MIT).

.. code-block:: bash

   sudo apt install mcprack-mcp-server-facebook

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``FACEBOOK_ACCESS_TOKEN``
     - yes
     - Page access token (secret store)
   * - ``FACEBOOK_PAGE_ID``
     - yes
     - Numeric Page id
   * - ``FACEBOOK_READ_ONLY``
     - no
     - ``true`` (companion default) registers no publish/edit/delete tools
   * - ``FACEBOOK_API_VERSION``
     - no
     - Graph API version (default ``v22.0``)
   * - ``FACEBOOK_TIMEOUT`` / ``FACEBOOK_MAX_CHARS`` / ``FACEBOOK_BULK_MAX``
     - no
     - Request and answer limits

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-facebook
   sudo mcprack server edit mcp-server-facebook \
       --set-env FACEBOOK_PAGE_ID=1234567890 \
       --add-secret-key FACEBOOK_ACCESS_TOKEN --allow-user-override
   sudo mcprack secret set mcp-server-facebook FACEBOOK_ACCESS_TOKEN

Read-only behaviour: companion sets ``FACEBOOK_READ_ONLY=true``.

Tools
-----

40 tools (upstream names unchanged). Read tools list posts and comments; write
tools publish, schedule, reply, hide or delete and stay off until read-only is
disabled.
