Connecting the MultiFlexi LLM agent
===================================

The ``multiflexi-llm`` package contains the **MCPRack LLM Agent** application.
It runs a language model as a MultiFlexi job and lets the model call MCP tools
through the mcprack aggregate URL. A job can therefore handle a request that
needs data from your MCP servers, for example "List Zabbix problems older than
one day".

The agent uses only the aggregate URL. It never connects to backends directly,
never uses their credentials and never starts local stdio servers. For the
full application reference, see the MultiFlexi documentation, chapter
*OpenAI-Compatible LLM Integration*.

Prepare mcprack
---------------

#. Create a separate least-privilege account for the jobs
   (:doc:`grant-access`).
#. Select only the servers the agent should use for that account.
#. Decide how the agent authenticates (see the next section).

Choose the aggregate URL
------------------------

mcprack shows one aggregate URL for all servers selected for an account.
Depending on the configuration, it has one of two forms. The agent accepts
both:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - URL shown by mcprack
     - Agent configuration
   * - ``https://mcprack.example.com/proxy/mcp/aggregate/<signed-token>``
       (default when OAuth is off)
     - Set ``MCPRACK_BASE_URL`` to ``https://mcprack.example.com`` and
       ``MCPRACK_MCP_URL`` to the full URL. ``MCPRACK_TOKEN`` can stay empty
       because the signed path authenticates the request.
   * - ``https://mcprack.example.com/proxy/mcp/aggregate``
       (OAuth on, or Bearer access)
     - Set ``MCPRACK_BASE_URL`` to ``https://mcprack.example.com`` and
       ``MCPRACK_TOKEN`` to an API token with ``proxy:access`` or an OAuth
       access token. Leave ``MCPRACK_MCP_URL`` empty.

The agent accepts ``MCPRACK_MCP_URL`` only as ``MCPRACK_BASE_URL`` followed by
``/proxy/mcp/aggregate`` and at most one token segment. It rejects any other
URL so that a token is never sent to a different server. ``MCPRACK_BASE_URL``
must therefore match the address mcprack uses in the URLs it generates
(``PUBLIC_BASE_URL``, see :doc:`../reference/configuration`), including any
path prefix.

A signed token in the URL stops working when you limit its age with
``PROXY_TOKEN_MAX_AGE_SECONDS`` or revoke the account's tokens
(:doc:`../concepts/relay-and-tokens`). A job template that stores such a URL
then fails until you paste a new one. For regularly scheduled jobs, prefer an
API token.

The agent requires HTTPS or a ``localhost`` address. For a trusted private
installation over HTTP, set ``MCPRACK_ALLOW_INSECURE=1``.

Model recommended by mcprack
----------------------------

With ``MCPRACK_USE_RECOMMENDED_LLM=1``, the agent loads its language model from
``GET /api/v1/me/agent``. This always needs ``MCPRACK_TOKEN`` with the
``config:read`` scope, even when you use a signed URL. An OAuth token needs the
``mcp`` and ``mcprack:read`` scopes.

Allowed tools
-------------

Set ``MCPRACK_ALLOWED_TOOLS`` to a JSON array of exact tool names as the
aggregate URL lists them, including the server prefix that mcprack assigns.
Wildcards are not supported. You can allow at most 128 tools, and each name
must have 1 to 64 letters, digits, ``_`` or ``-``. A tool whose prefixed name
is longer than 64 characters cannot be allowed.

.. warning::

   Listing a tool means the agent may run it unattended. The list does not
   prove that a tool only reads data. Review every tool and restrict the
   permissions of the mcprack account.

``MCPRACK_MAX_TOOL_CALLS`` limits the number of tool calls per job (default 8,
at most 64). Arguments and results of each call are limited to 64 KiB. The
language model must support OpenAI-style tool calling (``tools``).

If a transient error occurs after a tool call was sent, the job exits with
code 65 instead of 75. MultiFlexi then does not retry it automatically,
because the tool may already have changed data.

Example
-------

Run a request without an input file, using a signed aggregate URL. Replace the
example addresses and the tool name with your own values:

.. code-block:: bash

   mkdir -m 700 -p build/agent
   export MCPRACK_BASE_URL=https://mcprack.example.com
   : "${MCPRACK_MCP_URL:?Load the signed aggregate URL first}"
   export MCPRACK_TOKEN=''
   export MCPRACK_ALLOWED_TOOLS='["catalog__lookup"]'
   export LLM_BASE_URL=https://llm.example.com/v1
   export LLM_PROMPT='Look up the permitted test record and summarize it.'
   export OUTPUT_FILE="$PWD/build/agent/llm-output.txt"
   export RESULT_FILE="$PWD/build/agent/llm-report.json"
   multiflexi-llm --mcprack

The signed URL is a credential. Do not store it in a repository or in shared
scripts.
