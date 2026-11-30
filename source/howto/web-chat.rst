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
- The conversation stays in your browser tab. mcprack stores only an audit
  entry for each tool it executed.
- Nothing runs on the mcprack server itself: no shell, no files. To work with
  files, select a filesystem MCP server.
- *New chat* starts over.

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
