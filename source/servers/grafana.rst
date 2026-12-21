mcp-server-grafana
==================

.. image:: /_static/logos/grafana.png
   :alt: grafana logo
   :width: 96px
   :align: right

An MCP server for **Grafana**: dashboards, datasources, Prometheus/Loki queries,
alert rules, incidents and annotations. Companion package:
``mcprack-mcp-server-grafana``. Binary: ``/usr/bin/mcp-server-grafana``.

Packaged fork of `grafana/mcp-grafana <https://github.com/grafana/mcp-grafana>`_
(Apache-2.0).

.. code-block:: bash

   sudo apt install mcprack-mcp-server-grafana

Configuration
-------------

.. list-table::
   :header-rows: 1
   :widths: 34 10 56

   * - Variable
     - Required
     - Meaning
   * - ``GRAFANA_URL``
     - yes
     - Grafana instance URL (default ``http://localhost:3000``)
   * - ``GRAFANA_SERVICE_ACCOUNT_TOKEN``
     - recommended
     - Service account token (secret store)
   * - ``GRAFANA_USERNAME`` / ``GRAFANA_PASSWORD``
     - no
     - Basic-auth alternative to the token
   * - ``GRAFANA_ORG_ID``
     - no
     - Organization ID for multi-org instances
   * - ``GRAFANA_READ_ONLY``
     - no
     - ``true`` (companion default) starts with ``--disable-write``
   * - ``GRAFANA_USAGE_STATS``
     - no
     - Debian launcher defaults to ``disabled``

Registration:

.. code-block:: bash

   sudo mcprack server show mcp-server-grafana
   sudo mcprack server edit mcp-server-grafana \
       --set-env GRAFANA_URL=https://grafana.example.com \
       --add-secret-key GRAFANA_SERVICE_ACCOUNT_TOKEN
   sudo mcprack secret set mcp-server-grafana GRAFANA_SERVICE_ACCOUNT_TOKEN

Read-only behaviour: write tools stay off until ``GRAFANA_READ_ONLY=false``.

Tools
-----

Dashboards, panel queries, alerting, incidents and annotations. Exact counts
depend on which upstream tool groups you enable; the packaged launcher keeps
writes disabled by default.
