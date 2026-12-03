GDPR compliance
===============

This chapter helps you run mcprack in line with the General Data Protection
Regulation (EU) 2016/679. It lists the personal data mcprack stores, how long it
keeps it and how you answer requests from data subjects. It is not legal advice.

Overview
--------

mcprack keeps little personal data and is built so that you can account for it:

- **Data minimisation** — no request bodies, tool arguments, responses or chat
  conversations are stored; only who did what, when and from where.
- **Privacy by default** — no analytics, no tracking cookies, telemetry off until
  you configure it, web chat restricted per user.
- **Retention you control** — a configurable retention period for the audit
  trail and an archive command that exports before it deletes.
- **Data subject rights** — CLI and web tools to show, correct, restrict and
  delete an account and its data.
- **Security of processing** — two-factor authentication, encrypted credentials
  and a tamper-evident audit trail (Art. 32).

Roles
-----

You, the organisation that operates an mcprack instance, are the **controller** of
the personal data in it. mcprack is software you run on your own server; the
project does not receive any data from your installation. If a third party hosts
the instance for you, that party is your **processor** and needs a data
processing agreement.

The MCP servers you register (ERP, mail, monitoring, …) process data on their own
behalf. mcprack only forwards requests to them; it does not store request bodies,
tool arguments or responses. Cover those backend systems in your own records of
processing.

Personal data that mcprack stores
---------------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 45 30

   * - Where
     - Data
     - Notes
   * - User account
     - User name, e-mail, first and last name, account type (local or LDAP),
       administrator flag, creation time
     - LDAP accounts copy name and e-mail from the directory at every sign-in
   * - Sign-in secrets
     - Password hash (local accounts only), TOTP secret, hashed recovery codes
     - Never shown again after setup (:doc:`../security/two-factor`)
   * - API and OAuth tokens
     - Token hash, prefix, name, scopes, creation, last-use and expiry times
     - The token itself is shown once and never stored
       (:doc:`../concepts/relay-and-tokens`)
   * - Server choices
     - Subscribed servers, permissions, access requests
     - :doc:`../concepts/access-control`
   * - Personal credentials
     - Per-user override values for a server (for example a personal API key)
     - Encrypted in Vaultwarden or the local store
       (:doc:`../concepts/credentials`)
   * - Audit trail
     - Time, user, server, action, result, short message, source IP address,
       host name, request id
     - Never request bodies, tool arguments or credential values
       (:doc:`../concepts/audit`)
   * - Chat tool approvals
     - User, server, tool name, fingerprint of the tool definition, time of the
       approval
     - Stored when the user chooses **Always run** in the web chat; valid for
       ``CHAT_TOOL_APPROVAL_DAYS`` (default ``90``); the user revokes them under
       **Always-run tools** on the chat page (:doc:`../howto/web-chat`)
   * - Chat presets
     - Preset name, owner, scope, selected servers, users it is shared with
     - Created by the user in the web chat
   * - Login throttle
     - Failure counters per account and per address
     - Keys are keyed hashes; neither names nor addresses are stored
   * - Signed audit mirror
     - The same audit events, written to the system journal and
       ``/var/log/mcprack/audit.log``
     - Kept by journald and logrotate, outside the database
       (:doc:`../security/audit-mirror`)
   * - Web server logs
     - Gunicorn access and error logs in ``/var/log/mcprack/``, Apache logs:
       client IP address, time, requested URL
     - Rotated daily, 14 files kept (``/etc/logrotate.d/mcprack``); Apache
       follows its own logrotate settings

mcprack sets only session and CSRF cookies needed for sign-in. It contains no
analytics or tracking. OpenTelemetry export is off unless you set
``OTEL_ENABLED`` and point it at your own collector.

Web chat and the LLM
--------------------

The web chat (:doc:`../howto/web-chat`) does not store conversations on the
server: the browser keeps them in the tab (``sessionStorage``) and sends them with
every request. Each request, including the results of the tools the chat called,
goes to the LLM at ``RECOMMENDED_LLM_BASE_URL``. Tool results can contain personal
data from your backend systems.

- If you run the LLM yourself, it is part of your own processing.
- If someone else runs it, that party is your **processor** (or a recipient); you
  need a data processing agreement and, outside the EEA, a transfer mechanism.
- Turn the chat off for everybody with ``CHAT_ENABLED=false``, or for one person
  in **Admin → Users → Edit** (*May use the chat*).

Every tool call from the chat and every **Always run** approval writes an audit
entry with the tool name, never the arguments or the result.

Legal basis
-----------

For employees and contractors who use mcprack for their work, the usual basis is
the employment or service contract and your legitimate interest in securing
access to company systems (Art. 6(1)(b) and (f)). The audit trail serves the
security of processing (Art. 32). Record your own assessment in your records of
processing activities (Art. 30).

Records of processing
---------------------

For your record of processing activities (Art. 30), describe mcprack as one
processing activity, for example:

- **Purpose** — granting and controlling access of employees and their AI clients
  to MCP servers; security logging.
- **Categories of data subjects** — employees and contractors with an account.
- **Categories of data** — the table above.
- **Recipients** — administrators of the instance; the operator of the LLM when
  the web chat is on; your log management if you forward the journal.
- **Retention** — see below.
- **Technical and organisational measures** — see *Security of processing*.

The MCP servers behind mcprack are separate processing activities with their own
entries.

Retention
---------

- **Audit trail** — ``AUDIT_RETENTION_DAYS`` in ``/etc/mcprack/env`` (default
  ``90``). Nothing is deleted automatically; schedule the archive command, for
  example from cron:

  .. code-block:: bash

     sudo mcprack audit-archive --dry-run
     sudo mcprack audit-archive --format json --output /srv/archive/audit.json

  The command exports the old entries first, then deletes them, and writes one
  audit entry about the run. Apply a retention period to the exported archives
  too.

- **Audit mirror and web logs** — the shipped logrotate rule keeps 14 daily files
  of ``/var/log/mcprack/*.log``. Set the journal retention (``MaxRetentionSec=``
  in ``journald.conf``) and the ``rotate`` count in ``/etc/logrotate.d/mcprack``
  to match your policy. ``audit-verify`` needs the mirror for as long as the
  database keeps the rows, so keep at least ``AUDIT_RETENTION_DAYS`` of it.

- **Chat tool approvals** — expire after ``CHAT_TOOL_APPROVAL_DAYS``; an expired
  approval is no longer used, the row stays until the user revokes it or the
  account is deleted.

- **Accounts and tokens** — they stay until you delete them. Disable or delete
  accounts of people who leave, and give API tokens an expiry date.

Requests from data subjects
---------------------------

Right of access (Art. 15)
   Show the account in **Admin → Users** and export the person's audit entries:

   .. code-block:: bash

      sudo mcprack user list
      curl -s -H "Authorization: Bearer $TOKEN" \
           "https://mcprack.example.com/api/v1/audit-log?user_id=42"

   The user sees their own subscriptions, tokens and configuration in the
   portal.

Right to rectification (Art. 16)
   Correct a local account in **Admin → Users → Edit**. For LDAP accounts, correct
   the data in the directory; mcprack copies it at the next sign-in.

Right to erasure (Art. 17)
   Delete the account:

   .. code-block:: bash

      sudo mcprack user delete alice --yes

   The command stops the user's MCP processes and deletes the account with its
   API and OAuth tokens, subscriptions, permissions, personal credential
   overrides, chat tool approvals and chat presets. Existing audit entries stay, but their user reference becomes empty
   (``ON DELETE SET NULL``); the source address and time remain until the entry
   ages out. Keeping them for the retention period is usually justified as
   security logging (Art. 17(3)); state this in your privacy notice. The signed
   mirror keeps its lines until journald and logrotate remove them.

Right to restriction (Art. 18)
   Block sign-in without deleting data:

   .. code-block:: bash

      sudo mcprack user disable alice

Data portability (Art. 20)
   Hand over the generated client configuration (``sudo mcprack user config
   download alice claude``) and the audit export. mcprack keeps no other content
   created by the user.

Security of processing
----------------------

mcprack supports Art. 32 with two-factor authentication, login throttling, fresh
re-authentication for dangerous actions, encrypted credential storage, a command
and URL policy and a tamper-evident audit trail. Before you expose an instance to
the internet, go through :doc:`../security/internet-checklist`.

Data breaches
-------------

Use the audit trail and ``mcprack audit-verify`` to find out which accounts and
servers a breach touched, then revoke access:

.. code-block:: bash

   sudo mcprack audit-verify --strict
   sudo mcprack user revoke-tokens alice

Notify your supervisory authority within 72 hours when Art. 33 requires it.
