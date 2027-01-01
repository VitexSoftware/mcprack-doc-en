mcprack-sync-cursor
===================

.. image:: /_static/logos/cursor.png
   :alt: cursor logo
   :width: 96px
   :align: right

Keeps the **Cursor** IDE's ``mcp.json`` in sync with mcprack. Built on
:doc:`mcprack-client`; the key of the servers map is ``mcpServers``.

.. code-block:: bash

   sudo apt install mcprack-sync-cursor
   mcprack-sync-cursor configure --url https://mcprack.example.com --token-file ~/.config/mcprack/token
   mcprack-sync-cursor sync
   mcprack-sync-cursor sync --dry-run
   mcprack-sync-cursor status

The target file is the first that exists of ``~/.config/Cursor/User/mcp.json`` and
``~/.cursor/mcp.json`` (Linux; the macOS and Windows equivalents are used there);
otherwise the first is created. Override it with ``--config PATH``.

Automatic updates:

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-cursor.timer

The settings file is shared with the other sync tools. The commands ``configure``,
``sync`` and ``status`` and the safety rules are described in :doc:`mcprack-client`.

Server groups
-------------

Only the server groups you choose are registered in the client, one entry
``mcprack-<group>`` per group. Create groups at ``<mcprack>/groups``.
This needs ``mcprack-client`` 1.8.0 or newer and a current mcprack.

.. code-block:: bash

   mcprack-sync-cursor sync                 # asks which groups, then for confirmation
   mcprack-sync-cursor sync --group NAME    # no questions; repeatable

The choice is remembered. Unattended runs use it and never add a group by
themselves; without a confirmed choice they change nothing. After a sync in a
terminal you are offered the hourly systemd user timer.

Windows
-------

On Windows see the *Windows* section of :doc:`mcprack-client`.
Configuration: ``%USERPROFILE%\.cursor\mcp.json``
