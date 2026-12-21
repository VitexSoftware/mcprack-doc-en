MCP servers with a mcprack companion
====================================

These MCP servers are packaged as Debian packages **together with a companion
package** that registers them in a local mcprack catalog. Install the companion and
the server appears in the catalog; remove it and the entry disappears
(:doc:`companion-packages`).

.. list-table::
   :header-rows: 1
   :widths: 8 24 26 50

   * -
     - Server package
     - Companion
     - Integrates
   * - .. image:: /_static/logos/abraflexi.png
          :alt: abraflexi logo
          :width: 32px
     - :doc:`mcp-server-abraflexi <abraflexi>`
     - ``mcprack-mcp-server-abraflexi``
     - AbraFlexi ERP (74 tools)
   * - .. image:: /_static/logos/adb.png
          :alt: adb logo
          :width: 32px
     - :doc:`mcp-server-adb <adb>`
     - ``mcprack-mcp-server-adb``
     - Android phone control over ADB
   * - .. image:: /_static/logos/cc-token-saver.png
          :alt: cc-token-saver logo
          :width: 32px
     - :doc:`mcp-server-cc-token-saver <cc-token-saver>`
     - ``mcprack-mcp-server-cc-token-saver``
     - Local-LLM delegation (9 tools)
   * - .. image:: /_static/logos/cnb-cache.png
          :alt: cnb-cache logo
          :width: 32px
     - :doc:`mcp-server-cnb-cache <cnb-cache>`
     - ``mcprack-mcp-server-cnb-cache``
     - Czech National Bank rates via cnb-cache (read-only)
   * - .. image:: /_static/logos/coinbase.png
          :alt: coinbase logo
          :width: 32px
     - :doc:`mcp-server-coinbase <coinbase>`
     - ``mcprack-mcp-server-coinbase``
     - Coinbase Advanced Trade API
   * - .. image:: /_static/logos/datovka.png
          :alt: datovka logo
          :width: 32px
     - :doc:`mcp-server-datovka <datovka>`
     - ``mcprack-mcp-server-datovka``
     - Czech ISDS data boxes (10 tools)
   * - .. image:: /_static/logos/email.png
          :alt: email logo
          :width: 32px
     - :doc:`mcp-server-email <email>`
     - ``mcprack-mcp-server-email``
     - IMAP/SMTP email
   * - .. image:: /_static/logos/facebook.png
          :alt: facebook logo
          :width: 32px
     - :doc:`mcp-server-facebook <facebook>`
     - ``mcprack-mcp-server-facebook``
     - Facebook Page posts and comments (40 tools)
   * - .. image:: /_static/logos/filesystem.png
          :alt: filesystem logo
          :width: 32px
     - :doc:`mcp-server-filesystem <filesystem>`
     - ``mcprack-mcp-server-filesystem``
     - Linux filesystem operations (10 tools)
   * - .. image:: /_static/logos/googleoffice.png
          :alt: googleoffice logo
          :width: 32px
     - :doc:`mcp-server-googleoffice <googleoffice>`
     - ``mcprack-mcp-server-googleoffice``
     - Google Workspace
   * - .. image:: /_static/logos/grafana.png
          :alt: grafana logo
          :width: 32px
     - :doc:`mcp-server-grafana <grafana>`
     - ``mcprack-mcp-server-grafana``
     - Grafana dashboards, queries and alerting
   * - .. image:: /_static/logos/graylog.png
          :alt: graylog logo
          :width: 32px
     - :doc:`mcp-server-graylog <graylog>`
     - ``mcprack-mcp-server-graylog``
     - Graylog log management (bridge to built-in MCP, or 5 read-only REST tools)
   * - .. image:: /_static/logos/groupoffice.png
          :alt: groupoffice logo
          :width: 32px
     - :doc:`mcp-server-groupoffice <groupoffice>`
     - ``mcprack-mcp-server-groupoffice``
     - GroupOffice groupware (82 tools)
   * - .. image:: /_static/logos/invokeai.png
          :alt: invokeai logo
          :width: 32px
     - :doc:`mcp-server-invokeai <invokeai>`
     - ``mcprack-mcp-server-invokeai``
     - InvokeAI image generation (5 tools)
   * - .. image:: /_static/logos/ipex.png
          :alt: ipex logo
          :width: 32px
     - :doc:`mcp-server-ipex <ipex>`
     - ``mcprack-mcp-server-ipex``
     - IPEX B2B VoIP/mobile API
   * - .. image:: /_static/logos/librenms.png
          :alt: librenms logo
          :width: 32px
     - :doc:`mcp-server-librenms <librenms>`
     - ``mcprack-mcp-server-librenms``
     - LibreNMS network monitoring (113 tools)
   * - .. image:: /_static/logos/linkedin.png
          :alt: linkedin logo
          :width: 32px
     - :doc:`mcp-server-linkedin <linkedin>`
     - ``mcprack-mcp-server-linkedin``
     - LinkedIn through a browser session
   * - .. image:: /_static/logos/magento.png
          :alt: magento logo
          :width: 32px
     - :doc:`mcp-server-magento <magento>`
     - ``mcprack-mcp-server-magento``
     - Magento 2 store queries (14 tools)
   * - .. image:: /_static/logos/mastodon.png
          :alt: mastodon logo
          :width: 32px
     - :doc:`mcp-server-mastodon <mastodon>`
     - ``mcprack-mcp-server-mastodon``
     - Mastodon social network (54 tools)
   * - .. image:: /_static/logos/ms-365.png
          :alt: ms-365 logo
          :width: 32px
     - :doc:`mcp-server-ms-365 <ms-365>`
     - ``mcprack-mcp-server-ms-365``
     - Microsoft 365 mail, calendar and tasks
   * - .. image:: /_static/logos/multiflexi.png
          :alt: multiflexi logo
          :width: 32px
     - :doc:`mcp-server-multiflexi <multiflexi>`
     - ``mcprack-mcp-server-multiflexi``
     - MultiFlexi automation platform
   * - .. image:: /_static/logos/netbox.png
          :alt: netbox logo
          :width: 32px
     - :doc:`mcp-server-netbox <netbox>`
     - ``mcprack-mcp-server-netbox``
     - NetBox infrastructure data (read-only)
   * - .. image:: /_static/logos/nextcloud.png
          :alt: nextcloud logo
          :width: 32px
     - :doc:`mcp-server-nextcloud <nextcloud>`
     - ``mcprack-mcp-server-nextcloud``
     - Nextcloud groupware
   * - .. image:: /_static/logos/ollama.png
          :alt: ollama logo
          :width: 32px
     - :doc:`mcp-server-ollama <ollama>`
     - ``mcprack-mcp-server-ollama``
     - Local Ollama models as tools
   * - .. image:: /_static/logos/patreon.png
          :alt: patreon logo
          :width: 32px
     - :doc:`mcp-server-patreon <patreon>`
     - ``mcprack-mcp-server-patreon``
     - Patreon creator data
   * - .. image:: /_static/logos/pohoda.png
          :alt: pohoda logo
          :width: 32px
     - :doc:`mcp-server-pohoda <pohoda>`
     - ``mcprack-mcp-server-pohoda``
     - Stormware Pohoda via mServer
   * - .. image:: /_static/logos/raynet.png
          :alt: raynet logo
          :width: 32px
     - :doc:`mcp-server-raynet <raynet>`
     - ``mcprack-mcp-server-raynet``
     - Raynet CRM (59 tools)
   * - .. image:: /_static/logos/redmine.png
          :alt: redmine logo
          :width: 32px
     - :doc:`mcp-server-redmine <redmine>`
     - ``mcprack-mcp-server-redmine``
     - Redmine project management (79 tools)
   * -
     - :doc:`mcp-server-relate <relate>`
     - ``mcprack-mcp-server-relate``
     - Relate Cypher graph database
   * - .. image:: /_static/logos/semaphore.png
          :alt: semaphore logo
          :width: 32px
     - :doc:`mcp-server-semaphore <semaphore>`
     - ``mcprack-mcp-server-semaphore``
     - Semaphore UI (Ansible automation; 37 tools)
   * - .. image:: /_static/logos/snipeit.png
          :alt: snipeit logo
          :width: 32px
     - :doc:`mcp-server-snipeit <snipeit>`
     - ``mcprack-mcp-server-snipeit``
     - Snipe-IT asset management (~40 tools)
   * - .. image:: /_static/logos/subreg.png
          :alt: subreg logo
          :width: 32px
     - :doc:`mcp-server-subreg <subreg>`
     - ``mcprack-mcp-server-subreg``
     - Subreg.cz domain registrar (21 tools)
   * - .. image:: /_static/logos/twitter.png
          :alt: twitter logo
          :width: 32px
     - :doc:`mcp-server-twitter <twitter>`
     - ``mcprack-mcp-server-twitter``
     - X (Twitter) API v2 (24 tools)
   * - .. image:: /_static/logos/wakatime.png
          :alt: wakatime logo
          :width: 32px
     - :doc:`mcp-server-wakatime <wakatime>`
     - ``mcprack-mcp-server-wakatime``
     - WakaTime summaries (2 tools)
   * - .. image:: /_static/logos/warden.png
          :alt: warden logo
          :width: 32px
     - :doc:`mcp-server-warden <warden>`
     - ``mcprack-mcp-server-warden``
     - Vaultwarden/Bitwarden vault
   * - .. image:: /_static/logos/wazuh.png
          :alt: wazuh logo
          :width: 32px
     - :doc:`mcp-server-wazuh <wazuh>`
     - ``mcprack-mcp-server-wazuh``
     - Wazuh 5 security monitoring (12 tools)
   * - .. image:: /_static/logos/webdriver.png
          :alt: webdriver logo
          :width: 32px
     - :doc:`mcp-server-webdriver <webdriver>`
     - ``mcprack-mcp-server-webdriver``
     - Firefox browser automation (43 tools)
   * - .. image:: /_static/logos/zabbix.png
          :alt: zabbix logo
          :width: 32px
     - :doc:`mcp-server-zabbix <zabbix>`
     - ``mcprack-mcp-server-zabbix``
     - Zabbix monitoring (3 tools)

The tool counts are those of the current source. Every server in this list is
**read-only by default**: a variable named ``READ_ONLY``, ``*_READONLY`` or
similar must be set to ``false`` before any tool that changes something works. An
empty or unset value stays read-only. Keep it that way until a user actually needs
writes, and prefer a *per-user override* of the credentials over a shared account
with write rights.

Installing a server and registering it
--------------------------------------

.. code-block:: bash

   sudo apt install mcprack-mcp-server-mastodon     # pulls in mcp-server-mastodon
   sudo mcprack server show mcp-server-mastodon
   sudo mcprack server edit mcp-server-mastodon \
       --set-env MASTODON_INSTANCE=https://mastodon.social \
       --add-secret-key MASTODON_ACCESS_TOKEN --allow-user-override
   sudo mcprack secret set mcp-server-mastodon MASTODON_ACCESS_TOKEN

The registration contains only the command; **credentials are not part of it**. Set
them as described on each server's page.

Other MCP servers
-----------------

Any MCP server can be registered by hand (:doc:`../howto/register-server`) without
a companion package. A companion is worth building when you package the server for
Debian yourself (:doc:`../development/packaging-mcp-servers`).

Logos and product names belong to their respective owners; they are shown only to identify the integrated project.
