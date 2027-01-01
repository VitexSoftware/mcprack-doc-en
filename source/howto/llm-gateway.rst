LLM gateway: model choice, prices and usage
===========================================

The LLM gateway puts mcprack between the clients and the LLM server. Cline, the
web chat, policy-agent and multiflexi-llm then call
``https://mcprack.example.com/llm/v1`` (an OpenAI-compatible API) instead of
``llama-server`` directly. The gateway:

- offers **several models**; users pick one with the ``model`` field of a
  request, only from the models you allow them,
- writes every call to the **ledger** ``llm_usage``: tokens (cached ones
  included), server time, client and **price**,
- shows the prices to clients, so Cline displays an estimate of what a task
  costs instead of ``$0.00``.

The ledger is the basis for billing LLM services.

How it works
------------

.. code-block:: text

   Cline / chat / policy-agent / MultiFlexi
        │  Authorization: Bearer <personal key, scope llm:access>
        ▼
   mcprack /llm/v1  ── model alias → id on the server, row in llm_usage
        │  Authorization: Bearer <LLM_UPSTREAM_API_KEY>
        ▼
   llama-server (router mode, loads the model a request asks for)

- The client sends a model **alias** (e.g. ``qwen3.5-27b``); the gateway
  rewrites it to the id the LLM server knows and returns the alias in the answer.
- For a stream the gateway forces ``stream_options.include_usage`` so that the
  server reports the usage in the last chunk. When the client drops the stream,
  the row gets status ``aborted`` with whatever the server reported so far.
- Each row stores the prices valid at the time of the call; later price changes
  do not rewrite history.
- Cached prompt tokens (``prompt_tokens_details.cached_tokens``) are charged at
  the ``cacheRead`` price.

The LLM server in router mode
-----------------------------

``llama-server`` loads the model named in a request's ``model`` field when it
runs with ``--models-preset``. Example ``/etc/llama-server/models.ini``:

.. code-block:: ini

   [qwen3.5-27b]
   model = /var/lib/llm/Qwen_Qwen3.5-27B-Q5_K_M.gguf
   ctx-size = 32768
   cache-type-k = q8_0
   cache-type-v = q8_0
   flash-attn = on

   [qwen3.5-9b]
   model = /var/lib/llm/Qwen3.5-9B-Q6_K.gguf
   ctx-size = 131072

Run the server with the preset, keys and metrics, e.g. in
``/etc/llama-server/<instance>.env``:

.. code-block:: bash

   LLAMA_ARGS="--host 0.0.0.0 --port 8080 --models-preset /etc/llama-server/models.ini \
     --models-max 1 --models-autoload --api-key-file /etc/llama-server/keys \
     --metrics -ngl 99 -np 1 --jinja"

- ``--models-max 1``: one model on the GPUs at a time; switching takes tens of
  seconds. Loading time is not billed but delays the answer, so allow users only
  the models they need.
- ``--api-key-file``: llama-server refuses requests without a key, so nobody
  can bypass the gateway.

Turning the gateway on
----------------------

In ``/etc/mcprack/env``:

.. code-block:: bash

   LLM_UPSTREAM_BASE_URL=http://llm.example.com:8080/v1
   LLM_UPSTREAM_API_KEY_FILE=/etc/mcprack/llm-upstream.key
   # or LLM_UPSTREAM_API_KEY=...
   LLM_UPSTREAM_TIMEOUT=600

Several LLM servers
~~~~~~~~~~~~~~~~~~~

The ``local`` models can run on several llama.cpp machines, each with its own
set of models. ``LLM_UPSTREAM_*`` stays the backend named ``local``; add more on
**Admin → LLM Backends**, over ``GET``/``POST /api/v1/admin/llm/backends`` and
``PUT``/``DELETE …/backends/<name>``, or on the command line:

.. code-block:: bash

   sudo mcprack llm backend add gpu2 --url http://10.0.0.2:8080/v1 --max-parallel 4 --api-key-file -
   sudo mcprack llm sync                  # or: llm sync --backend gpu2
   sudo mcprack llm backend list
   sudo mcprack llm backend test gpu2
   sudo mcprack llm backend set gpu2 --disable

.. figure:: /_static/screenshots/admin-llm-backends.png
   :alt: Admin → LLM Backends
   :width: 100%

   Admin → LLM Backends

Check the connection to every source on **Source LLM Diagnostics** with
**Test source LLM connectivity**. When all is well, each source is *reachable*
and lists its models:

.. figure:: /_static/screenshots/admin-llm-diagnostics.png
   :alt: Source LLM Diagnostics after a successful test
   :width: 100%

   Source LLM Diagnostics after a successful test

A model offered by several backends is listed **once** and has one price. For
each call mcprack picks, in this order: a machine with a free slot
(``max_parallel``, use the ``--parallel`` of llama-server), the one that
answered the same user and client in the last 10 minutes (prompt cache), one
with the model already loaded, then the least busy one with the lower
``priority``. When a machine cannot be reached or answers 502/503/504, the call
goes to the next one and the failed one is avoided for 30 s. A request that was
refused, or timed out while being computed, is not repeated.

- Under one model id every machine must run the same model and quantization;
  mcprack cannot check that. A machine with a smaller context is used only when
  no other can take the call (**LLM Models** shows a warning).
- One call runs on one machine: more machines mean more calls at once, not a
  faster answer or a larger model.
- Each call in progress holds a gunicorn thread; with more machines raise
  ``GUNICORN_THREADS``. The **Source LLM Diagnostics** page warns when there
  are too few.
- The usage ledger records the backend (``llm usage --group-by backend``,
  administrators only). Keys are stored encrypted and never shown again.

OpenRouter.ai as a second upstream
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Besides (or instead of) the local server the gateway can serve models from
`OpenRouter <https://openrouter.ai>`_. Every model has a ``provider`` (``local``
or ``openrouter``); users pick from both through the same ``/llm/v1`` and the
same personal key. The OpenRouter key stays on the server.

.. code-block:: bash

   LLM_OPENROUTER_API_KEY_FILE=/etc/mcprack/openrouter.key   # or LLM_OPENROUTER_API_KEY=...
   LLM_OPENROUTER_MARGIN=0.3          # added to OpenRouter's prices (0.3 = +30 %)
   # optional: LLM_OPENROUTER_BASE_URL, LLM_OPENROUTER_TIMEOUT (120),
   # LLM_OPENROUTER_APP_URL (default PUBLIC_BASE_URL), LLM_OPENROUTER_APP_TITLE (mcprack)

.. code-block:: bash

   sudo mcprack llm sync --provider openrouter     # lists hundreds of models, all disabled
   sudo mcprack llm model set anthropic/claude-sonnet-4.5 --enable

``llm sync`` takes prices (per million tokens, plus the margin), context size,
vision and reasoning support from OpenRouter; such models keep following
OpenRouter's price list (``price_auto``) until you set a price by hand. The
ledger bills the price list, and also stores what OpenRouter reported charging
(``usage.cost``; shown by ``mcprack llm usage`` as *upstream*) so the margin can
be checked. A provider without a key offers no models.

The ledger never bills less than what OpenRouter charged plus the margin
(``usage.cost`` × (1 + ``LLM_OPENROUTER_MARGIN``)). This covers fees that a
per-token price cannot express: images, web search and cache writes. Do not edit
OpenRouter prices by hand: control the margin only through
``LLM_OPENROUTER_MARGIN`` and let ``llm sync`` recompute the prices.

Then offer the models:

.. code-block:: bash

   sudo mcprack db upgrade
   sudo mcprack llm model add qwen3.5-27b --upstream qwen3.5-27b \
     --name "Qwen3.5 27B" --context-window 32768 --default
   sudo mcprack llm model add qwen3.5-9b --upstream qwen3.5-9b --context-window 131072
   sudo mcprack llm model list

An installation that so far offered only ``RECOMMENDED_LLM_MODEL`` takes that
model over with ``sudo mcprack llm seed``.

With the gateway on, ``GET /api/v1/me/agent`` returns the gateway address, the
allowed models with their prices and, instead of a shared key,
``api_key: null`` plus ``api_key_endpoint``. ``RECOMMENDED_LLM_API_KEY`` is no
longer handed out.

Keeping the model list in sync with the LLM server
--------------------------------------------------

The gateway can reconcile its model table with what the LLM server lists on
``GET /models``:

.. code-block:: bash

   sudo mcprack llm sync           # --quiet for cron/systemd
   # or: Admin → LLM models → Load models from upstream

- A model the server offers and mcprack does not know is created **disabled**
  (alias = upstream id), so nothing is exposed before you set a price and
  enable it.
- A known model that disappears from the server is marked **unavailable**: it
  is hidden from users and refused by the gateway, but its settings, grants and
  usage history stay. It becomes available again when the server lists it.
- If the server is unreachable or lists no models at all, nothing is changed.

The Debian package ships ``llm-sync.service`` and ``llm-sync.timer`` that run
the sync every 10 minutes (check with ``systemctl list-timers '*llm-sync*'``;
enable the timer if your distribution does not do so on install). The sync needs
``LLM_UPSTREAM_BASE_URL`` (and the key, if any). It is blocked in the demo
instance and, in the web UI, requires a recent sign-in like other
administrator changes.

Enabling and pricing models (web UI)
------------------------------------

**Admin → LLM models** lists every model with its status, context window and
price. Click **Edit** to enable a model and set its prices without the command
line:

.. figure:: /_static/screenshots/admin-llm.png
   :alt: Admin → LLM models
   :width: 100%

   Admin → LLM models

.. figure:: /_static/screenshots/admin-llm-model-edit.png
   :alt: Admin → LLM models → Edit
   :width: 100%

   Admin → LLM models → Edit

The form sets what ``mcprack llm model set`` sets:

- **Enabled** offers the model to users; **Default model** makes it the
  default. A model the server no longer lists (*gone upstream*) cannot be
  enabled.
- **Prices** are USD per million tokens (input, output, cache read). Changing a
  price by hand turns off *Keep prices in step with the provider*, so
  ``llm sync`` no longer overwrites it; leave the price alone to keep following
  the provider's list.
- **Context window**, **max input/output tokens**, **vision**, **reasoning
  efforts** and **thinking toggle** describe what the model can do (see
  *Reasoning controls* below).

Saving needs a recent sign-in, like other sensitive administrator changes, and
is written to the audit log. The instance in demo mode refuses it.

Your own key (web UI)
---------------------

When the gateway is on, every signed-in user finds **LLM gateway** in the
sidebar (``/account/llm``). Pick the agent (Cline, OpenCode, Hermes Agent or
any OpenAI-compatible client), optionally a host name, and mcprack creates a
key with the ``llm:access`` scope only and shows a ready setup for that agent.
The key is displayed **once**; creating another one for the same agent and
host revokes the previous one, and keys can be revoked from the same page.
Personal tokens for other purposes (``mcprack-sync-*``, MCP relay) are on
``/account/tokens``.

.. figure:: /_static/screenshots/account-llm.png
   :alt: LLM gateway: address and models, a new key with the agent setup and the key list
   :width: 100%

   Address and models, a freshly created key with its setup, and your keys

Macros in a server's environment
--------------------------------

An MCP server registered in mcprack can call the gateway too - and its tokens
are then counted to the user who uses it. Instead of fixed values, put these
macros into the server's environment variables (Admin → Servers → edit →
*Environment Variables*):

.. code-block:: bash

   OPENAI_BASE_URL={MCPRACK_LLM_URL}
   OPENAI_API_KEY={MCPRACK_LLM_KEY}
   LOCAL_MODEL_NAME=qwen3.5-27b      # an alias the user is allowed to use

- ``{MCPRACK_LLM_URL}`` is replaced with ``PUBLIC_BASE_URL`` + ``/llm/v1``
  every time the configuration is read. The macro itself stays stored, so the
  address follows a change of ``PUBLIC_BASE_URL``.
- ``{MCPRACK_LLM_KEY}`` is a personal gateway key of the user the server
  instance runs for. mcprack mints it on the first start of that user's
  instance, keeps the raw key only in the private proxy state
  (``/run/mcprack``) and reuses it while its token is valid. The key appears
  on ``/account/llm`` as ``llm:mcp-<server name>`` and can be revoked there;
  the next start mints a new one. Every call is written to ``llm_usage``
  under that user, so ``group_by=user`` shows who consumed what.

Macros apply to servers mcprack starts as a local command (stdio);
``{MCPRACK_LLM_KEY}`` is not replaced for a purely network server (only
``url``). A macro mcprack does not know is left untouched, so a typo stays
visible in the process environment. ``{MCPRACK_LLM_KEY}`` needs a configured
gateway (``LLM_UPSTREAM_*`` or ``LLM_OPENROUTER_*``); both macros need
``PUBLIC_BASE_URL``.

Reasoning controls
------------------

A model can offer the chat a reasoning picker: ``--reasoning-efforts
low,medium,high`` (sent as ``reasoning_effort``) and/or ``--thinking-toggle``
(adds "Off", sent as ``chat_template_kwargs: {"enable_thinking": false}``), set
with ``mcprack llm model add|set`` or the admin API. When a user may use
several models, the chat header shows a model picker and the conversation cost
is counted per call at the price of the model that answered.

Who may use which model
-----------------------

A user without restrictions may use every enabled model. To restrict:

.. code-block:: bash

   sudo mcprack llm model grant alice qwen3.5-9b      # only this model
   sudo mcprack llm model grant alice                 # all of them again
   sudo mcprack llm model set qwen3-14b --disable     # offer it to nobody

Keys
----

The gateway accepts a personal API token with the ``llm:access`` scope (or an
unrestricted token). A client mints its own key with ``POST /api/v1/me/llm-key``
(``{"client": "cline", "host": "pc1"}``); the calling token needs ``llm:access``
or ``tokens:manage``. An older key of the same client and host is revoked. The
key lives ``API_TOKEN_DEFAULT_EXPIRY_DAYS`` and never longer than the token
that minted it.

- **Cline**: ``mcprack-sync-cline`` mints and renews its key itself
  (:doc:`../clients/sync-cline`). Add the ``llm:access`` scope to the sync token.
- **policy-agent**: store the tenant's key in a file and set
  ``llm: {base_url: https://mcprack.example.com/llm/v1, model: qwen3.5-27b,
  api_key_file: /etc/policy-agent/secrets/<tenant>.llm-key}``.
- **multiflexi-llm**: with ``MCPRACK_USE_RECOMMENDED_LLM=1`` it uses
  ``MCPRACK_TOKEN`` directly (it needs ``llm:access``), see
  :doc:`connect-multiflexi-llm`.

The ledger names the client from the ``X-MCPRack-Client`` header, otherwise
from the token name.

Prices: cost-based
------------------

Prices are **USD per million tokens**, the unit Cline shows. Set them by hand
(``mcprack llm model set qwen3.5-27b --price-input 0.6 --price-output 11
--price-cache-read 0.06``) or compute them from your costs:

.. code-block:: text

   hourly cost [CZK] = power [kW] × price of 1 kWh + hardware price / (lifetime [h] × utilization)
   input  [USD / 1M] = hourly cost / (prompt tokens per hour)    × (1 + margin) / USD rate
   output [USD / 1M] = hourly cost / (generated tokens per hour) × (1 + margin) / USD rate
   cacheRead         = input × LLM_PRICE_CACHE_READ_SHARE

This calculation applies to local models (provider ``local``). Models from
OpenRouter follow its price list, see above.

The parameters live in ``/etc/mcprack/env``. Each can be overridden by a
command option.

.. list-table::
   :header-rows: 1
   :widths: 38 14 48

   * - Variable
     - Default
     - Meaning
   * - ``LLM_PRICE_POWER_W``
     - 450
     - power draw of the server under load [W]
   * - ``LLM_PRICE_KWH_CZK``
     - 6
     - price of 1 kWh [CZK]
   * - ``LLM_PRICE_CAPEX_CZK``
     - 60000
     - hardware price [CZK]
   * - ``LLM_PRICE_LIFETIME_YEARS``
     - 3
     - hardware lifetime [years]
   * - ``LLM_PRICE_UTILIZATION``
     - 0.3
     - share of the time the server is busy (0–1)
   * - ``LLM_PRICE_MARGIN``
     - 0.3
     - margin (0.3 = +30 %)
   * - ``LLM_PRICE_CACHE_READ_SHARE``
     - 0.1
     - cache-read price as a share of the input price
   * - ``LLM_PRICE_USD_CZK``
     - 21
     - CNB rate [CZK per 1 USD]; keep it current

Example with the defaults: electricity costs 0.45 kW × 6 CZK = 2.70 CZK/h,
hardware depreciation 60,000 / (3 × 8,760 h × 0.3) = 7.61 CZK/h, 10.31 CZK/h in
total. At 500 tok/s for the prompt and 30 tok/s for generation, input comes to
≈ $0.35 and output to ≈ $5.91 per million tokens. ``LLM_PRICE_UTILIZATION``
has the largest effect: the depreciation is divided only by the hours the
server actually works. At a utilization of 1.0 the hourly cost would drop to
4.98 CZK.

Recommended procedure:

#. Set the parameters to match the real server (power under load, hardware
   price, current rate).
#. Let the model run through the gateway for a while so the ledger collects
   call timings.
#. Run ``llm calibrate`` and check the speeds and prices it prints.
#. Write them with ``--apply``.
#. Optionally fine-tune the prices by hand in **Admin → LLM models**; a manual
   price change turns off automatic repricing.

.. code-block:: bash

   # for a known speed (tokens/s)
   sudo mcprack llm price-calc --prompt-tps 400 --generation-tps 16
   # from the speed measured in the ledger over the last 30 days; --apply writes the prices
   sudo mcprack llm calibrate --days 30
   sudo mcprack llm calibrate --days 30 --apply

``calibrate`` uses the times llama-server reports for every call
(``prompt_ms``, ``predicted_ms``) and only calls with at least 256 prompt
tokens, respectively 32 generated tokens.

Usage
-----

.. code-block:: bash

   sudo mcprack llm usage --month 2026-12 --group-by user --usd-czk 21.5

- ``GET /api/v1/me/llm/usage?month=2026-12&group_by=model``: your own usage
  (scope ``profile:read`` or ``llm:access``),
- ``GET /api/v1/admin/llm/usage?month=2026-12&group_by=user&usd_czk=21.5``:
  every user (the billing basis),
- ``group_by``: ``user``, ``model``, ``client``, ``day``, ``month``, ``backend``
  (``user`` and ``backend`` for administrators only);
  ``from``/``to`` (``to`` exclusive) instead of ``month``.

Every user sees their own usage (calls, tokens, price in USD per month, grouped
by model, client or day) on the page ``/account/usage`` (sidebar *LLM usage*).
Agents can read it with the management MCP tool ``mcprack_get_llm_usage``
(administrators also ``mcprack_admin_get_llm_usage``). The upstream price
(*upstream*) is not shown to users.

Web chat calls are always recorded with client ``web-chat``, also without the
gateway (then priced with ``CHAT_PRICE_*``).

Price list over the REST API: ``GET``/``POST /api/v1/admin/llm/models``,
``PUT``/``PATCH``/``DELETE /api/v1/admin/llm/models/<alias>``.

Billing image and video generation
----------------------------------

With **Price per GPU second (USD)** set on a server (Admin → Servers → edit,
or ``price_gpu_second`` in ``PUT /api/v1/admin/servers/<id>``), generation is
charged by the run time of the job. The server has to report that time in the
tool result, as ``mcp-server-invokeai`` does; other servers stay free. The
charges appear in the same reports as LLM usage, with the time in
``gpu_seconds``.

Each job is billed once, at the price valid when it was queued. Failed and
canceled jobs are not billed. Jobs whose result nobody fetched are collected by
``mcprack billing settle`` (the ``mcprack.billing-settle.timer`` unit). A user
who points a private instance at their own InvokeAI is charged there as well.
