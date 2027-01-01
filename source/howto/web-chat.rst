Use the web chat
================

When the administrator has configured the recommended LLM
(``RECOMMENDED_LLM_BASE_URL`` + ``RECOMMENDED_LLM_MODEL``, see
:doc:`../clients/sync-cline`), mcprack shows **Chat** in the navigation. It is
a simple browser counterpart of Cline CLI: you talk to the LLM, and the LLM can
use the MCP servers you selected in mcprack as tools.

How it works
------------

- The tools are your **selected** MCP servers, reached through your own
  aggregate endpoint — the same selection, permissions and credentials as in
  any MCP client.
- Every tool call is shown with its arguments. It runs only after you click
  **Run**; **Deny** tells the model you refused. Tools that declare themselves
  read-only can be approved automatically: tick *Auto-approve read-only tools*.
- The conversation stays in your browser tab until you click **Save chat**.
  mcprack otherwise stores only an audit entry for each tool it executed (and
  your persistent tool approvals).
- Nothing runs on the mcprack server itself: no shell, no files. To work with
  files, select a filesystem MCP server.
- *New chat* starts over.

Servers and groups
------------------

- The icons under the chat are the servers you subscribed to. They turn green,
  orange or red once their tool list was checked. Click an icon to leave that
  server out in this tab (click again to bring it back) — useful to free room
  in a small context window; the tooltip tells roughly how many tokens its
  tools take. Ctrl+click opens the server's page.
- A **server group** (a named server set, edited on *Servers → Groups*) can be
  chosen when the chat starts. Switching the group compacts the conversation
  and loads the new group's tools into an empty context. A group is limited by
  your permissions, not by your subscription.
- Each group is also an MCP endpoint of its own for other agents:
  ``/proxy/mcp/aggregate/p/<group id>`` (see :doc:`connect-other-clients`).

Test a server from its page
---------------------------

- A server's page lists the server groups that contain it (marked *Inactive*
  when you do not subscribe to the server), and **Create group** makes a new
  private group with this server.
- When a local LLM is available and you subscribe to the server, **New test
  chat** opens a chat with that model and only this server and sends a
  diagnostic prompt. Approve the tool call as usual.
- Under the final answer the chat itself says **Verified** when a tool of the
  server really returned a result, otherwise **Not verified**, whatever the
  model claims.

Context, cost and commands
--------------------------

- Under the message box the chat shows the tokens the conversation used and,
  when a price is known, its cost. With the LLM gateway the price of the model
  that answered is used (:doc:`llm-gateway`).
- When the tool definitions do not fit a small model's context window, the chat
  first shortens their descriptions and then lets the model pick the servers a
  message needs from their names; only those tools are sent for that turn.
- ``/compact`` (or the *Compact* button) replaces the conversation with an
  LLM-written summary, ``/clear`` starts a new chat, ``/help`` lists commands.
- With several models available, a model picker (and, for models that support
  it, a reasoning-effort or thinking switch) appears in the header.

Files, saved chats and export
-----------------------------

- Attachments and files produced by tools are kept privately by mcprack as
  *artifacts*; the model refers to them by ``artifact_id`` and mcprack hands
  tools a local path or a short-lived signed URL, so an intranet-only MCP
  server never has to be reachable from your browser. Images returned by tools
  are shown inline.
- Every user has a storage quota (default 256 MiB); a meter next to the context
  meter shows it. Files of an unsaved chat expire after 24 hours.
- **Save chat** keeps the conversation and its files privately; saved chats can
  be reopened, continued and deleted, and are autosaved after later turns.
- **Download Markdown / HTML / JSON** exports the current conversation without
  uploading it. The HTML file is self-contained and works offline.

Administrator
-------------

- The chat is **allowed for every user by default**, so it is ready as soon as
  a working LLM is configured.
- Take it away from a user, or give it back: Admin → Users → edit →
  *May use the chat*, or the REST API
  ``PUT /api/v1/admin/users/<id>`` with ``{"chat_allowed": false}``.
- ``CHAT_ENABLED=false`` in ``/etc/mcprack/env`` hides the chat for everybody.
- Optional: ``CHAT_SYSTEM_PROMPT``, ``CHAT_LLM_TIMEOUT`` (100 s),
  ``CHAT_TOOL_TIMEOUT`` (90 s), ``CHAT_RATE_LIMIT`` (60/min),
  ``CHAT_TOOL_RATE_LIMIT`` (120/min).
- Files: ``CHAT_ARTIFACT_DIR``, ``CHAT_ARTIFACT_MAX_BYTES`` (16 MiB),
  ``CHAT_ARTIFACT_TTL_SECONDS`` (86400), ``CHAT_ARTIFACT_DEFAULT_QUOTA_BYTES``
  (256 MiB). A per-user quota (MB, ``0`` = no files) is set in Admin → Users →
  edit. An administrator can delete a user's saved chat there or with
  ``DELETE /api/v1/admin/users/<id>/chats/<chat_id>``.
- Context: ``CHAT_TOOLS_LIST_TIMEOUT`` (30 s), ``CHAT_TOOLS_LIST_CONCURRENCY``
  (3), ``CHAT_TOOLS_CONTEXT_SHARE`` (0.5).
- Cost without the gateway: ``CHAT_PRICE_INPUT_PER_MTOK``,
  ``CHAT_PRICE_OUTPUT_PER_MTOK``, ``CHAT_CREDIT_UNIT``.
- Reasoning picker without the gateway: ``RECOMMENDED_LLM_REASONING_EFFORTS``
  (e.g. ``low,medium,high``), ``RECOMMENDED_LLM_THINKING_TOGGLE=true``.
