SBOM process
============

A software bill of materials (SBOM) lists every component of an installation with
its exact version. You need it to answer "are we affected?" when a vulnerability
is published, and customers or auditors may ask for it. It is also the basis for
vulnerability handling under the Cyber Resilience Act (:doc:`cra`).

Format
------

Use `CycloneDX <https://cyclonedx.org/>`_ JSON. Most vulnerability scanners and
customer portals read it, and a maintained generator exists for each kind of
component in an mcprack installation: the Debian package database (converted
below with ``jq``) and Python requirement files (``cyclonedx-py``). Name the
files ``<name>.<ecosystem>.cdx.json`` so that several of them can sit side by
side.

mcprack does not ship a ready-made SBOM file. Every component of a Debian
installation is a Debian package, so you build the SBOM from the package database
of the host where mcprack runs. Repeat the procedure after every upgrade.

What belongs in the SBOM
------------------------

- the ``mcprack`` package and everything it depends on (Python libraries,
  ``gunicorn``, ``python3-fastmcp`` and the system packages below them);
- every installed ``mcprack-mcp-server-*`` companion package and the MCP server
  package it pulls in (:doc:`../servers/companion-packages`);
- MCP servers that mcprack installed itself with ``pip``, ``npm`` or ``docker``
  — those are not Debian packages and need a separate list (see below).

Step 1: collect the Debian packages
-----------------------------------

Resolve the dependency closure of mcprack and of the installed companion
packages, limited to what is installed:

.. code-block:: bash

   companions=$(dpkg-query -W -f='${db:Status-Abbrev} ${binary:Package}\n' \
       'mcprack-mcp-server-*' 2>/dev/null | awk '$1 == "ii" { print $2 }')

   apt-cache depends --recurse --installed --no-recommends --no-suggests \
       --no-conflicts --no-breaks --no-replaces --no-enhances \
       mcprack $companions \
     | grep -v '^[ <]' | sort -u > mcprack-closure.txt

   xargs dpkg-query -W \
       -f='${binary:Package}\t${Version}\t${Architecture}\t${source:Package}\n' \
       < mcprack-closure.txt 2>/dev/null > mcprack-packages.tsv

``mcprack-packages.tsv`` has one line per package: name, version, architecture and
source package. The source package is what Debian security advisories refer to.

Step 2: convert to CycloneDX
----------------------------

Most vulnerability scanners and customer portals read CycloneDX JSON. Convert the
list with ``jq``; each component gets a ``pkg:deb`` package URL:

.. code-block:: bash

   . /etc/os-release
   jq -R -s --arg distro "$ID-$VERSION_ID" --arg os "$ID" '{
     bomFormat: "CycloneDX", specVersion: "1.5", version: 1,
     metadata: {timestamp: (now | todate)},
     components: [split("\n")[] | select(length > 0) | split("\t") | {
       type: "library", name: .[0], version: .[1],
       purl: "pkg:deb/\($os)/\(.[0])@\(.[1] | @uri)?arch=\(.[2])&distro=\($distro)"
     }]
   }' mcprack-packages.tsv > mcprack-sbom.cdx.json

Step 3: add servers installed outside Debian
--------------------------------------------

For each server that mcprack installed with ``pip``, ``npm`` or ``docker``,
``mcprack server show`` prints the method and version:

.. code-block:: bash

   sudo mcprack server list
   sudo mcprack server show my-server | grep '^installed:'

The REST API returns the same data as ``install_method``, ``package_spec`` and
``installed_version`` (``GET /api/v1/servers``, :doc:`../reference/rest-api`).
Add these servers to the SBOM by hand, with a ``pkg:pypi``, ``pkg:npm`` or
``pkg:docker`` package URL. Keep ``INSTALL_REQUIRE_PINNED=true`` (the default) so
that every installed version is exact (:doc:`../security/policies`).

Step 4: check for known vulnerabilities
---------------------------------------

Compare the installed packages with the Debian security tracker:

.. code-block:: bash

   sudo apt install debsecan
   debsecan --suite "$VERSION_CODENAME" --only-fixed

``--only-fixed`` lists vulnerabilities for which a fixed package is available;
install the updates with ``apt upgrade``. Feed ``mcprack-sbom.cdx.json`` to your
own scanner if you use one.

SBOM of the mcprack source
--------------------------

The steps above describe what is installed on a host. To list what the mcprack
source itself depends on — for example before you build your own package — run
the CycloneDX generator for Python on a checkout of the repository:

.. code-block:: bash

   pipx install cyclonedx-bom
   cd mcprack
   cyclonedx-py requirements requirements.txt --of JSON \
       -o mcprack.python.cdx.json

Repeat it for ``requirements-db.txt`` and ``requirements-otel.txt`` if you install
those optional extras. ``requirements.txt`` gives version ranges, not exact
versions, so the generator warns *component has no pinned version* and the
resulting SBOM names the components without versions. For an exact inventory use
the host-based procedure above.

Coverage and gaps
-----------------

- The project publishes no SBOM file with a release; you generate it yourself
  with the procedure on this page.
- No CI job generates an SBOM yet.
- The Python requirement files are not pinned, so the source SBOM has no
  versions; the host SBOM has them.
- MCP servers installed with ``pip``, ``npm`` or ``docker`` are added by hand
  (step 3).

Keep and refresh
----------------

- Store the SBOM with the date and host name, next to your change records.
- Generate it again after every ``apt upgrade`` that touches the packages in
  ``mcprack-packages.tsv`` and after you register or install a new MCP server.
- Hand the CycloneDX file to customers or auditors who ask for it; it contains
  package names and versions only, no configuration or credentials.
