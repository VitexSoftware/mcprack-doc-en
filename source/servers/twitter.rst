mcp-server-twitter
==================

.. image:: /_static/logos/twitter.png
   :alt: twitter logo
   :width: 96px
   :align: right

An MCP server for **X (Twitter)** over API v2: search, timelines, users,
followers, mentions, posting, likes and bookmarks. Companion package:
``mcprack-mcp-server-twitter``. Binary: ``/usr/bin/mcp-server-twitter``.

Fork of `rafaljanicki/x-twitter-mcp-server
<https://github.com/rafaljanicki/x-twitter-mcp-server>`_ (MIT).

.. code-block:: bash

   sudo apt install mcprack-mcp-server-twitter

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``TWITTER_BEARER_TOKEN``
     - for read-only
     - App-only bearer token (secret store)
   * - ``TWITTER_API_KEY`` / ``TWITTER_API_SECRET`` /
       ``TWITTER_ACCESS_TOKEN`` / ``TWITTER_ACCESS_TOKEN_SECRET``
     - for posting
     - OAuth 1.0a credentials (secret store)
   * - ``TWITTER_OAUTH2_USER_ACCESS_TOKEN``
     - bookmarks
     - OAuth 2.0 user token with bookmark scopes
   * - ``TWITTER_READ_ONLY``
     - no
     - ``true`` (companion default) hides post/like/bookmark tools
   * - ``TWITTER_MEDIA_DIR``
     - no
     - Folder images may be read from for ``post_tweet``

Either the bearer token or the four OAuth 1.0a values must be set.

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-twitter
   sudo mcprack server edit mcp-server-twitter \
       --add-secret-key TWITTER_BEARER_TOKEN --allow-user-override
   sudo mcprack secret set mcp-server-twitter TWITTER_BEARER_TOKEN

Read-only behaviour: companion sets ``TWITTER_READ_ONLY=true``.

Tools
-----

24 tools (upstream names unchanged). Some X API features need a paid access tier;
the API reports that as an error.
