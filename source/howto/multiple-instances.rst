Several instances of one server
===============================

Sometimes you need the same MCP server twice with a different configuration,
for example an e-mail server for ``sales@`` and another one for ``finance@``.

Create an instance
------------------

#. Open the server's page from *MCP servers*.
#. Under *More instances for you* enter a short name (1-12 characters: a-z,
   0-9 and ``_``) and optionally a label, then choose *Create instance*.
#. Fill in the personal configuration of the new instance.

The short name becomes part of the tool names, for example
``email_finance__search``. Only you can see your instances. They take the
endpoint and defaults from the original server and stop working when you lose
access to it. Deleting an instance removes its configuration and secrets.

The server must allow user overrides. At most ten instances of one server per
user are possible.

Service logo and package icon
-----------------------------

Server listings show the logo of the service a server connects to, for example
AbraFlexi. The server's page adds a small badge with the icon of the Debian
package. A server without a service logo shows the package icon.

Your own icons
--------------

Under *Your icon* on a server's page upload a PNG, JPEG, GIF, WebP or SVG file
of at most 256 KB. It replaces the default icon for you only.

With an AI agent
----------------

The :doc:`management MCP server <manage-with-ai-agent>` offers
``mcprack_create_instance``, ``mcprack_list_instances``,
``mcprack_update_instance``, ``mcprack_delete_instance``,
``mcprack_set_server_icon`` and ``mcprack_reset_server_icon``. Configure the
new instance with ``mcprack_set_configuration``.
