mcprack-sync-codex
==================

.. image:: /_static/logos/codex.png
   :alt: codex logo
   :width: 96px
   :align: right

``mcprack-sync-codex`` sets up `OpenAI Codex <https://github.com/openai/codex>`_
from mcprack: the MCP servers you selected and your Agent Skills. It is built on
:doc:`mcprack-client`. Codex itself (CLI, IDE extension or the ChatGPT desktop
app) is installed separately. Codex cannot use mcprack's LLM gateway: it needs
the Responses API, which the gateway does not offer.

Install and set up
------------------

Create a personal API token in mcprack with the scopes ``config:read`` and
``proxy:access``. Codex reaches the MCP servers through mcprack's relay with
this token, so ``proxy:access`` is required.

.. code-block:: bash

   sudo apt install mcprack-sync-codex
   mcprack-sync-codex configure --url https://mcprack.example.com   # asks for the token
   mcprack-sync-codex sync
   codex mcp list

What it writes
--------------

The configuration is in ``~/.codex`` (or ``$CODEX_HOME`` when set; it has to be
an existing directory):

``config.toml``
   ``[mcp_servers.<name>]`` tables with ``url`` and
   ``bearer_token_env_var = "MCPRACK_TOKEN"``. Comments, other tables, your own
   servers and your per-server settings (``enabled``, timeouts,
   ``enabled_tools``, …) stay. Comments directly after a server that gets
   removed, before the next table, belong to it and go with it. The previous
   file is kept as ``config.toml.bak``.

``.env``
   ``MCPRACK_TOKEN``, mode ``0600``. ``config.toml`` holds only the variable
   name.

Skills go to ``~/.agents/skills``, see :doc:`/howto/skills`.

Synchronise
-----------

.. code-block:: bash

   mcprack-sync-codex sync
   mcprack-sync-codex sync --dry-run
   mcprack-sync-codex status

Restart Codex after a synchronisation.

Automatic updates
-----------------

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-codex.timer
