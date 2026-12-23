mcprack-tui
===========

.. image:: /_static/logos/mcprack-tui.svg
   :alt: mcprack-tui logo
   :width: 96px
   :align: right

`mcprack-tui <https://github.com/VitexSoftware/mcprack-tui>`_ is a keyboard driven
terminal application that controls a mcprack instance. It uses only the
:doc:`REST API <../reference/rest-api>`, so the instance can be on another
machine. The interface is available in English and Czech.

It is not a sync tool: it does not change the configuration of an AI client on its
own. It is not built on :doc:`mcprack-client` either, but it reads the same
``client.env`` files.

.. figure:: /_static/screenshots/mcprack-tui.png
   :alt: mcprack-tui with agent terminals, a chat window and the model picker
   :width: 100%

   mcprack-tui with agent terminals (omp, Claude Code, Hermes, Cline), a chat window and the model picker

Install
-------

.. code-block:: bash

   sudo apt install mcprack-tui

Create a token
--------------

Open *API tokens* in the web UI and choose the purpose *Terminal application
(mcprack-tui)*. This purpose is available from mcprack 1.13. It covers the
everyday work of a user, but not the *API tokens* screen of the application and
not administration.

With an older mcprack, or when you need ``tokens:manage`` or ``admin:*``, create
the token on the mcprack server:

.. code-block:: bash

   sudo mcprack user token create alice --name tui@laptop \
       --scope profile:read --scope servers:read --scope selections:manage \
       --scope overrides:manage --scope config:read --scope llm:access \
       --scope admin:read --scope admin:write \
       --expires-in-days 30 --output tui.token

``--output`` writes the token to a file with mode ``0600`` instead of printing it. The file belongs to the account that ran the command, here
``root``.
Leave out the ``admin:*`` scopes for a user who is not an administrator. Without
any ``--scope`` the token is unrestricted.

The scopes you need depend on what you want to do:

.. list-table::
   :header-rows: 1
   :widths: 60 40

   * - Task
     - Scope
   * - Recognise your account and role
     - ``profile:read``
   * - Browse the catalog, your instances and your access requests
     - ``servers:read``
   * - Subscribe, request access, manage instances and Agent Skills
     - ``selections:manage``
   * - Configure a server for yourself
     - ``overrides:manage``
   * - Preview and save a client configuration
     - ``config:read``
   * - List LLM models
     - ``config:read`` or ``llm:access``
   * - See your LLM usage
     - ``profile:read`` or ``llm:access``
   * - List, create and revoke API tokens
     - ``tokens:manage``
   * - View the administration screens
     - ``admin:read``
   * - Change things in the administration screens
     - ``admin:write``

Without ``profile:read`` the application cannot recognise an administrator.

Connect
-------

.. code-block:: bash

   mcprack-tui

On the first start the application asks for the URL of the instance and the token.
You can change them later in *MCPrack → Connection*. Settings are taken from, in
this order:

#. the environment variables ``MCPRACK_URL``, ``MCPRACK_TOKEN`` and
   ``MCPRACK_ALLOW_INSECURE``
#. ``~/.config/mcprack/client.env``, written with mode ``0600``
#. ``/etc/mcprack/client.env``

.. code-block:: bash

   MCPRACK_URL=https://mcprack.example.com
   MCPRACK_TOKEN=mcpk_...

One run controls one instance, and the status line always shows which one. To
control another instance, give its settings file. The environment and the other
files are then ignored:

.. code-block:: bash

   mcprack-tui --envfile=other.env

What you can do
---------------

*Catalog*
   MCP servers (subscribe, request access, configure, reset, create a private
   instance), private instances, access requests, Agent Skills, client
   configuration (preview and save) and API tokens.

*LLM*
   The models you may use and your usage by month.

*Administration*
   Servers, users with their permissions and subscriptions, access requests,
   templates, private instances of all users, LLM models, backends and usage, and
   the audit log.

*MCPrack → Status* shows the health of the instance, your account and your MCP
servers. Change the language in the *Help* menu.

Use the web UI for chat, installing and testing servers, setting up two-factor
authentication, training data, and the environment and secrets of a server.

Keys
----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Key
     - Action
   * - ``Enter``
     - Open the detail
   * - ``n``, ``Ins``
     - New item
   * - ``e``
     - Edit
   * - ``d``, ``Del``
     - Delete or revoke, after a confirmation
   * - ``r``
     - Refresh
   * - ``/``
     - Filter
   * - ``i``, ``F2``
     - Actions; in a form ``F2`` offers the possible values
   * - ``Alt-I``
     - Status
   * - ``F10``, ``F6``, ``F5``
     - Menu, next window, zoom
   * - ``Alt-F3``, ``Alt-X``
     - Close the window, exit

Security
--------

- The token is sent only over ``https`` or to the same computer. Plain ``http`` to
  another host needs ``MCPRACK_ALLOW_INSECURE=1``; use it only on a trusted private
  network. Redirects are not followed.
- Stored secrets are never read or displayed. Saving your configuration of a server
  therefore replaces it whole: enter every value you want to keep. Keys that already
  have a value are marked ``+``.
- A new API token is shown once. Saved files have mode ``0600``.

.. warning::

   A token that reaches the admin API is a credential outside the second factor
   (see :doc:`../concepts/relay-and-tokens`). Give such a token a short lifetime
   and revoke it when you no longer need it.
