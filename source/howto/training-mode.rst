Training mode (pay with data)
=============================

An administrator can offer selected users **local** language models without
billing: instead of paying money, the user agrees that their prompts and the
model's answers are kept and used to train language models. The feature has to be
switched on in configuration and granted to the user, and the user has to
consent.

Turning it on (administrator)
-----------------------------

1. Set ``TRAINING_MODE_ENABLED=true`` in ``/etc/mcprack/env`` and restart
   mcprack.
2. In **Admin → Users**, tick *May pay with data* for the user, or run
   ``mcprack training grant <user>``.

``mcprack training revoke <user>`` takes the option away and drops the consent.

Consenting (user)
-----------------

On the **Training mode** page (``/account/training``) read the terms, tick the
box and press *I agree*. Consent can only be given from a signed-in browser
session.

What is collected and not billed
--------------------------------

Calls to local models through the LLM gateway (``/llm/v1``) and the web chat are
kept: the messages (including tool calls and tool results, which may contain data
from your MCP servers) and the answers. Authentication headers and provider keys
are not stored.

Calls to external providers (OpenRouter) and embeddings are not collected and are
billed as usual.

.. warning::

   Do not send passwords, other people's personal data or anything you may not
   share.

Withdrawing and deleting
------------------------

Consent can be withdrawn at any time, which stops collection immediately.
*Withdraw and delete my data* or *Delete my collected data* also removes what was
already stored. An administrator can delete a user's data from the user form.
When the version of the terms changes, the user has to consent again.

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Variable
     - Default
     - Meaning
   * - ``TRAINING_MODE_ENABLED``
     - ``false``
     - Turns the whole feature on.
   * - ``TRAINING_CONSENT_VERSION``
     - ``1``
     - Version of the terms. Changing it voids existing consents.
   * - ``TRAINING_SAMPLE_MAX_BYTES``
     - ``2097152``
     - Largest stored size of one sample; longer content is truncated or skipped.
   * - ``TRAINING_SAMPLE_RETENTION_DAYS``
     - ``0``
     - ``mcprack chat-cleanup`` deletes older samples; ``0`` keeps them.

Export
------

``mcprack training export [--since YYYY-MM-DD] [--output FILE]`` writes the
samples as JSON Lines without user name or id. The export is audited. The message
content itself is not anonymised, so treat the file as confidential.
