mcprack-sync-hermes
===================

.. image:: /_static/logos/hermes.png
   :alt: hermes logo
   :width: 96px
   :align: right

``mcprack-sync-hermes`` sets up `Hermes Agent
<https://github.com/NousResearch/hermes-agent>`_ from mcprack: the MCP servers
you selected and the LLM mcprack recommends. It is built on
:doc:`mcprack-client`. Hermes Agent itself is installed separately.

Install and set up
------------------

Create a personal API token in mcprack with the scopes ``config:read``,
``proxy:access`` and ``llm:access``. Hermes reaches the MCP servers through
mcprack's relay with this token, so ``proxy:access`` is required.

.. code-block:: bash

   sudo apt install mcprack-sync-hermes
   mcprack-sync-hermes configure --url https://mcprack.example.com   # asks for the token
   mcprack-sync-hermes sync --set-default
   hermes mcp list

What it writes
--------------

All files are in ``~/.hermes`` (``$HERMES_HOME`` when set):

``config.yaml``
   ``mcp_servers``, ``providers.mcprack`` and, with ``--set-default`` or on a
   fresh install, ``model``. Your comments, your own servers and the per-server
   settings you made (``enabled``, ``timeout``, ``tools``, …) are kept.

``.env``
   ``MCPRACK_TOKEN`` and ``MCPRACK_LLM_KEY``, mode ``0600``. ``config.yaml``
   only references them.

Once Hermes has an address for the ``mcprack`` provider, a plain (timer) sync
does not switch it to a different one. It warns instead; ``sync --set-default``
accepts the new address.

Sync
----

.. code-block:: bash

   mcprack-sync-hermes sync                 # servers + LLM
   mcprack-sync-hermes sync --set-default   # also make the LLM the default
   mcprack-sync-hermes sync --no-llm        # servers only
   mcprack-sync-hermes sync --dry-run
   mcprack-sync-hermes status

In a running Hermes session use ``/reload mcp`` after a sync.

Automatic updates
-----------------

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-hermes.timer
