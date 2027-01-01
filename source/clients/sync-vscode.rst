mcprack-sync-vscode
===================

.. image:: /_static/logos/vscode.png
   :alt: vscode logo
   :width: 96px
   :align: right

Keeps the **VS Code / GitHub Copilot** ``mcp.json`` in sync with mcprack. Built on
:doc:`mcprack-client`. VS Code names the servers map ``servers`` (not
``mcpServers``), and the tool requests the ``vscode`` format from mcprack.

.. code-block:: bash

   sudo apt install mcprack-sync-vscode
   mcprack-sync-vscode configure --url https://mcprack.example.com --token-file ~/.config/mcprack/token
   mcprack-sync-vscode sync
   mcprack-sync-vscode status

The target is the first existing of ``~/.config/Code/User/mcp.json`` and the
``Code - Insiders`` equivalent (Linux), otherwise the stable VS Code user path.
Override with ``--config PATH``.

.. code-block:: bash

   systemctl --user enable --now mcprack-sync-vscode.timer

See :doc:`mcprack-client` for the settings file, the validation of what the server
sends and the exit status.

Server groups
-------------

Only the server groups you choose are registered in the client, one entry
``mcprack-<group>`` per group. Create groups at ``<mcprack>/groups``.
This needs ``mcprack-client`` 1.8.0 or newer and a current mcprack.

.. code-block:: bash

   mcprack-sync-vscode sync                 # asks which groups, then for confirmation
   mcprack-sync-vscode sync --group NAME    # no questions; repeatable

The choice is remembered. Unattended runs use it and never add a group by
themselves; without a confirmed choice they change nothing. After a sync in a
terminal you are offered the hourly systemd user timer.

Windows
-------

On Windows see the *Windows* section of :doc:`mcprack-client`.
Configuration: ``%APPDATA%\Code\User\mcp.json``
