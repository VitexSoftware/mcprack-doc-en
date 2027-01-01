mcprack-sync-cline (recommended agent)
======================================

.. image:: /_static/logos/cline.png
   :alt: cline logo
   :width: 96px
   :align: right

mcprack recommends the open-source **Cline CLI** (command ``cline``, Debian
package ``cline-client``) with a self-hosted LLM as the AI agent for its users.
``mcprack-sync-cline`` sets Cline up in one step: the MCP servers you selected
in mcprack, and the LLM your mcprack advertises. Built on :doc:`mcprack-client`.

Server groups
-------------

Only the server groups you choose are registered in the client, one entry
``mcprack-<group>`` per group. Create groups at ``<mcprack>/groups``.
This needs ``mcprack-client`` 1.8.0 or newer and a current mcprack.

.. code-block:: bash

   mcprack-sync-cline sync                 # asks which groups, then for confirmation
   mcprack-sync-cline sync --group NAME    # no questions; repeatable

The choice is remembered. Unattended runs use it and never add a group by
themselves; without a confirmed choice they change nothing. After a sync in a
terminal you are offered the hourly systemd user timer.

Install and set up
------------------

Create a personal API token in mcprack (user menu → API tokens) with the scope
``config:read`` — plus ``proxy:access`` when the instance runs with OAuth.

.. code-block:: bash

   sudo apt install cline-client mcprack-sync-cline
   mcprack-sync-cline configure --url https://mcprack.example.com   # asks for the token
   mcprack-sync-cline sync --set-default
   cline "which MCP tools do you have?"

A ready-made example with your instance's address is also on the ``/view/cline``
page (the "Easiest: mcprack-sync-cline" card).

What it writes
--------------

All files live under ``~/.cline/data/settings/`` (``$CLINE_DIR/data/settings/``
when ``CLINE_DIR`` is set) and are created ``0600``:

``cline_mcp_settings.json``
   One ``streamableHttp`` entry per server mcprack sends (by default the single
   aggregate ``mcprack``). Your own local servers stay. On a managed entry what
   you set in Cline — ``disabled``, ``autoApprove``, ``alwaysAllow``,
   ``timeout`` — is kept.

``providers.json``
   The advertised LLM (for example ``openai-compatible`` at
   ``http://10.11.182.105:8080/v1``), in the same shape ``cline auth`` writes.
   It becomes Cline's default provider with ``--set-default``, or when Cline has
   no default yet. Other providers are left alone. Once Cline has an address
   for that provider, a plain (timer) sync does not switch it to a different
   one — it warns; ``sync --set-default`` accepts the new address.

``models.json``
   The model's context window, when mcprack advertises one.

.. note::

   Cline does not expand ``${VAR}`` in a server's URL or headers. The file
   therefore holds your personal access URL — or, with OAuth on, your token as
   an ``Authorization`` header. Keep it private; revoke it in mcprack if it
   leaks.

Sync
----

.. code-block:: bash

   mcprack-sync-cline sync                 # servers + LLM
   mcprack-sync-cline sync --set-default   # also make the LLM the default provider
   mcprack-sync-cline sync --no-llm        # servers only
   mcprack-sync-cline sync --dry-run
   mcprack-sync-cline status

Automatic updates
-----------------

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-cline.timer

Administrator: advertising the LLM
----------------------------------

In ``/etc/mcprack/env``:

.. code-block:: bash

   RECOMMENDED_AGENT=cline                                 # the default
   RECOMMENDED_LLM_BASE_URL=http://10.11.182.105:8080/v1
   RECOMMENDED_LLM_MODEL=/var/lib/llm/Qwen3.5-9B-Q6_K.gguf
   RECOMMENDED_LLM_CONTEXT_WINDOW=65536                    # optional
   #RECOMMENDED_LLM_PROVIDER=openai-compatible             # the default
   #RECOMMENDED_LLM_API_KEY=none                           # given to every user!

Users see it on the catalog page (the *Cline CLI* card is first and marked
*Recommended*), through ``GET /api/v1/me/agent`` and the management MCP tool
``mcprack_get_recommended_agent``. Check a user's setup with
``mcprack user config verify USERNAME cline``.

With the LLM gateway (:doc:`../howto/llm-gateway`) ``mcprack-sync-cline``
writes **every** model you may use into Cline, with its price (``pricing`` in
``models.json``), so Cline shows what a task costs and you switch models right
in Cline. For the gateway the tool mints its own key
(``POST /api/v1/me/llm-key``) and renews it when it expires; the sync token
therefore also needs the ``llm:access`` scope. Moving from the LLM's direct
address to the gateway is an address change: run
``mcprack-sync-cline sync --set-default`` once.

Without the sync tool
---------------------

*Client configuration* on the Cline card shows equivalent commands:

.. code-block:: bash

   cline mcp add mcprack '<your aggregate URL>' --transport streamableHttp --yes
   cline auth -p openai-compatible -b http://10.11.182.105:8080/v1 -m /var/lib/llm/Qwen3.5-9B-Q6_K.gguf -k none

Windows
-------

On Windows see the *Windows* section of :doc:`mcprack-client`.
Configuration: ``%USERPROFILE%\.cline\data\settings\``
