mcprack-sync-omp
================

.. image:: /_static/logos/omp.png
   :alt: omp logo
   :width: 96px
   :align: right

``mcprack-sync-omp`` merges the MCP servers you selected in mcprack into the
configuration of `oh-my-pi <https://github.com/can1357/oh-my-pi>`_ (``omp``).
It is built on :doc:`mcprack-client`. oh-my-pi itself is installed separately.

Server groups
-------------

Only the server groups you choose are registered in the client, one entry
``mcprack-<group>`` per group. Create groups at ``<mcprack>/groups``.
This needs ``mcprack-client`` 1.8.0 or newer and a current mcprack.

.. code-block:: bash

   mcprack-sync-omp sync                 # asks which groups, then for confirmation
   mcprack-sync-omp sync --group NAME    # no questions; repeatable

The choice is remembered. Unattended runs use it and never add a group by
themselves; without a confirmed choice they change nothing. After a sync in a
terminal you are offered the hourly systemd user timer.

Install and set up
------------------

Create a personal API token in mcprack with the scopes ``config:read`` and
``proxy:access``. omp reaches the MCP servers through mcprack's relay with this
token.

.. code-block:: bash

   sudo apt install mcprack-sync-omp
   mcprack-sync-omp configure --url https://mcprack.example.com
   mcprack-sync-omp sync

Then run ``/mcp list`` in omp.

What it writes
--------------

All files are in ``~/.omp/agent`` (``OMP_PROFILE`` and ``PI_CODING_AGENT_DIR``
are honoured):

``mcp.json``
   The ``mcpServers`` entries mcprack manages. Your own servers,
   ``disabledServers`` and your ``enabled`` or ``timeout`` settings are kept.

``.env``
   ``MCPRACK_TOKEN``, mode ``0600``. ``mcp.json`` only references it.

On a mcprack instance with OAuth the entries carry no token; sign in from omp
with ``/mcp reauth <name>``.

Sync
----

.. code-block:: bash

   mcprack-sync-omp sync --dry-run
   mcprack-sync-omp sync --no-env
   OMP_PROFILE=work mcprack-sync-omp sync
   mcprack-sync-omp status

Security
--------

Any MCP configuration omp loads can refer to ``${MCPRACK_TOKEN}``, including one
shipped in a project you open. Do not run omp in untrusted directories.
The sync refuses answers that would make omp run a command or read another
environment variable.

Automatic updates
-----------------

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-omp.timer

Windows
-------

On Windows see the *Windows* section of :doc:`mcprack-client`.
Configuration: ``%USERPROFILE%\.omp\agent\mcp.json``
