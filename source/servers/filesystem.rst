mcp-server-filesystem
=====================

.. image:: /_static/logos/filesystem.png
   :alt: filesystem logo
   :width: 96px
   :align: right

An MCP server exposing Linux **filesystem** operations, built on FastMCP. Companion
package: ``mcprack-mcp-server-filesystem``. Binary:
``/usr/bin/mcp-server-filesystem``.

.. code-block:: bash

   sudo apt install mcprack-mcp-server-filesystem

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Variable
     - Meaning
   * - ``FS_ROOT``
     - Directory every path is confined to (default: the working directory at
       start-up). Paths are resolved against it and rejected if they escape it.
   * - ``FS_READONLY``
     - ``true`` by default; ``false`` allows the mutating tools. Empty or unset is
       read-only.

Tools
-----

- Read-only: ``list_dir``, ``read_file``, ``stat``, ``exists``, ``glob_search``.
- Mutating (need ``FS_READONLY=false``): ``write_file``, ``mkdir``, ``delete``,
  ``move``, ``copy``.

.. warning::

   Under mcprack the server runs as the ``mcprack`` service user **on the mcprack
   host**, so ``FS_ROOT`` is a directory of that host and the files are readable by
   that user. Point ``FS_ROOT`` at a dedicated directory, never at ``/``, and keep
   ``FS_READONLY=true`` unless users really need to write.

Chat files (mcprack 1.14 and newer)
-----------------------------------

The companion package presets ``FS_ROOT={MCPRACK_CHAT_FILES}`` and
``FS_READONLY=false`` unless the administrator configured ``FS_ROOT``. Each user
then works only with the files of their own web chats, one folder per chat. The
model reads the attachments, and files it writes into the chat's folder are
offered for download in the chat; sound files can also be played there.

A tool call of any server using ``{MCPRACK_CHAT_FILES}`` may write outside the
chat folders, for example a music generator whose output directory is that
macro. Such new files are added to the current chat (mcprack 1.15 and newer),
so a saved chat keeps them.

- The user's quota does not stop such writes; the model is only warned.
- Files outside a saved chat are deleted after ``CHAT_ARTIFACT_TTL_SECONDS``.
- Only an administrator can set ``FS_ROOT`` and ``FS_READONLY``.

Registering with a root directory
---------------------------------

.. code-block:: bash

   sudo mcprack server edit mcp-server-filesystem --set-env FS_ROOT=/srv/shared
   sudo mcprack server test mcp-server-filesystem
