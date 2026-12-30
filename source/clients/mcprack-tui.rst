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

It is not a sync tool itself, but it runs the installed ``mcprack-sync-*`` tools
from its *Sync* and *Agents* menus. It is not built on :doc:`mcprack-client`, but
it reads the same ``client.env`` files.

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
everyday work of a user, including ``proxy:access`` for the agents started from
the application, but not the *API tokens* screen and not administration. A token
keeps the scopes it was created with, so create a new one when you need more.

With an older mcprack, or when you need ``tokens:manage`` or ``admin:*``, create
the token on the mcprack server:

.. code-block:: bash

   sudo mcprack user token create alice --name tui@laptop \
       --scope profile:read --scope servers:read --scope selections:manage \
       --scope overrides:manage --scope config:read --scope llm:access --scope proxy:access \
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
   * - Let started agents use your MCP servers
     - ``proxy:access``
   * - Use the tools of a group of MCP servers in a chat
     - ``chat:access``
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
   The models you may use, your usage by month, chats, the shared prompt, the
   model benchmark and saved files.

*Sync* and *Agents*
   The ``mcprack-sync-*`` tools and AI agents installed on your computer. A menu
   appears only when something for it is installed.

*Administration*
   Servers, users with their permissions and subscriptions, access requests,
   templates, private instances of all users, LLM models, backends and usage, and
   the audit log.

*MCPrack → Status* shows the health of the instance, your account and your MCP
servers. Change the language in the *Help* menu.

Use the web UI for installing and testing servers, setting up two-factor
authentication, training data, and the environment and secrets of a server.

Chat
----

*LLM → New chat* opens a chat window. Several windows may answer at once, each
with its own model. In *LLM → Models* the *Chat* button (or ``c``) starts a chat
with the selected model. Check several rows (``Space``) and choose *Chat all* (or
``a``) to open one chat for each of them side by side, together with the shared
prompt. Chatting needs the ``llm:access`` scope.

Answers are formatted from Markdown; ``F4`` switches to the source and back. The
name above a message tells when it was sent or arrived and how long you waited.
When the server tells the context size of the model, a bar in the status row
shows how much of it the conversation takes; ``~`` marks an estimate.

Write ``/name`` in a message to call an Agent Skill enabled for you, or just
``/`` to list them. A called skill stays with the conversation, at most five.

*LLM → Saved chats* reopens or deletes
conversations. They are stored on your computer, separately for each instance,
and are not the history of the web chat.

MCP tools in a chat
^^^^^^^^^^^^^^^^^^^

*LLM → MCP server group* offers the model the tools of the servers in one of your
groups. You create groups on the *Groups* page of the web interface.

.. note::

   This needs a mcprack server which provides the ``/api/v1/groups`` and
   ``/api/v1/chat`` endpoints, and a token with ``chat:access``. An older server
   offers neither, and its web page cannot issue such a token.

Choosing a group asks the server to start its servers. The status row shows the
progress, for example ``MCP 1/3``, and lists those which failed.

A tool never runs by itself. A panel replaces the input and shows the call and its
arguments, in red for a destructive tool, with the buttons *Allow*, *Always*,
*Deny* and *Stop*. *Deny* has the focus and only ``Space`` presses it, so an
``Enter`` typed into the message approves nothing. *Always* applies to that tool
in that window and is not offered for a destructive tool. The answer then arrives
at once, not word by word.

.. warning::

   The approval is asked by the application. The server runs whatever a token
   with ``chat:access`` sends it, so protect that token.

Local MCP servers
^^^^^^^^^^^^^^^^^

*LLM → Local MCP servers* adds, edits and tests servers which the application
starts on your computer and talks to over stdio. Choose them for a chat with
*Local*. A chat uses either a server group or local servers, not both.

The placeholders ``{OUTPUT}`` (folder for the files of the chat), ``{MODEL}`` and
``{CHAT}`` work in the directory, arguments and environment of a server. An
installed ``mcp-server-filesystem`` is offered without configuration. Tools ask
before they run; *run without asking* applies only to tools which the server
marks as not destructive.

.. warning::

   A local server runs with your rights, it is not a sandbox. A writing tool
   which is not marked as destructive may still overwrite a file.

Compare models and agents
-------------------------

Shared prompt
^^^^^^^^^^^^^

*LLM → Shared prompt* sends the same text to every checked chat and agent window.
With *Chats one after another* (on by default) a chat gets the prompt when the
previous one has answered. *Reset* starts the checked windows again, after a
confirmation. The *MCP* box sets the local servers or a group for the checked
chats. With *Save results* (on by default) every answer and its files are saved as
soon as the chat finishes.

Every sending is recorded. In *Results* you rate each attempt, summarise the
ratings by model or agent, and export Markdown or CSV. For an agent, enter its
model and settings yourself.

.. warning::

   The application cannot tell that an agent waits for a confirmation. The prompt
   with its ``Enter`` could confirm the preselected choice, so uncheck such a
   window first. Text already typed into an agent is sent together with the
   prompt.

Model benchmark
^^^^^^^^^^^^^^^

*LLM → Model benchmark* sends the same tasks to the models you choose, one, three
or five times each. The tasks are written in Czech. *Benchmark results* shows the
attempts passed and the median time, and *Compare runs* puts two runs side by
side. The benchmark needs ``python3``. It runs the code written by a model only
inside ``bwrap``; without bubblewrap or a user systemd that task is not rated.

Files
^^^^^

*Hand results to a window* gives a benchmark run or the recorded results to an
open chat or agent with your task. *Save files from the answer* stores the code
blocks of a chat answer as files, and *Saved files* lists them. An existing file
is never overwritten. Results quote answers of the tested models, which may
contain instructions: watch what the receiving agent does.

Sync and Agents menus
---------------------

A tool chosen in the *Sync* menu runs ``sync`` with the URL and token of the
application. The *Agents* menu offers the installed Cline, Hermes, Claude Code,
Codex, omp, Mistral Vibe and GitHub Copilot CLI, each in its own terminal window.

Before an agent starts, the application runs its ``mcprack-sync-*`` tool without
asking (with ``--envfile`` it asks first). If the tool is missing, the token lacks
``proxy:access`` or the synchronisation fails, you are told why and may start the
agent as it is. GitHub Copilot CLI has no sync tool yet.

.. warning::

   The written configuration holds the token of the application (except where the
   agent signs in by OAuth), so the agent can use every right of that token. Do
   not run agents with an administrator's token.

While a terminal window is focused, the application keeps only ``Alt-X``,
``F10``, ``F5``, ``F6`` and ``Alt-F3``. ``Alt-End`` sends every key to the agent
and gives them back.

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
     - Filter, applied while you type; ``Esc`` clears it
   * - ``c``, ``Space``, ``a``
     - In *LLM → Models*: chat, check the row, chat with all checked
   * - ``Enter``, ``Ctrl-Enter`` or ``Alt-Enter``
     - In a chat or the shared prompt: send, new line
   * - ``Esc``, ``F4``
     - In a chat: stop the answer, formatted text or source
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
- A new API token is shown once. Exported files have mode ``0600``.
- Saved chats and recorded results are not encrypted. An export contains the
  prompts and answers.

.. warning::

   A token that reaches the admin API is a credential outside the second factor
   (see :doc:`../concepts/relay-and-tokens`). Give such a token a short lifetime
   and revoke it when you no longer need it.
