CRA scope notes
===============

The Cyber Resilience Act (Regulation (EU) 2024/2847, CRA) sets security
requirements for products with digital elements placed on the EU market. These
notes explain how it relates to mcprack.

.. warning::

   This page collects facts relevant to a CRA scope assessment. **It is not a
   legal determination.** Whether your use of mcprack falls within the scope of
   the CRA, and which obligations follow, is for you to confirm with your counsel,
   taking into account the guidance of the European Commission.

Key dates
---------

.. list-table::
   :widths: 25 75

   * - 10 December 2024
     - The CRA entered into force.
   * - 11 September 2026
     - Manufacturers must report actively exploited vulnerabilities and severe
       incidents (Art. 14).
   * - 11 December 2027
     - All other obligations apply, including the essential requirements and
       the CE marking.

What mcprack is
---------------

mcprack is free and open-source software under the MIT licence. The project
publishes the source code on GitHub and Debian packages in its own repository
free of charge. Free and open-source software that is developed or supplied
outside a commercial activity is not placed on the market in the sense of the
CRA (recitals 18 and 19), so the manufacturer obligations do not apply to the
project itself.

Monetisation and hosted instances
---------------------------------

Whether software is made available "in the course of a commercial activity"
depends on more than its licence. Charging for the software itself, for a
product that contains it, or for services tied to it can bring a supply of
mcprack within scope, even though the code stays free. The European Commission's
guidance on how to apply this test to free and open-source software decides such
cases; this page draws no conclusion for any specific offer, including paid
support or hosting offered by VitexSoftware or by anyone else.

If you build such an offer on mcprack, assess it on its own facts with your
counsel.

Who carries the obligations
---------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Your situation
     - What follows
   * - You run mcprack for your own organisation
     - You use the software; you are not a manufacturer. The CRA does not add
       duties, but NIS2 or your own security policy may require patch management
       and an SBOM (:doc:`sbom`).
   * - You sell a product or appliance that contains mcprack, or charge for it
     - You are the manufacturer of that product. You must assess its
       risks, handle its vulnerabilities, report under Art. 14 and support it for
       its support period. mcprack is one of your components: exercise due
       diligence (Art. 13(5)) and keep it updated.
   * - You offer mcprack only as a hosted service (SaaS)
     - Remote data processing solutions fall under the CRA only as part of a
       product. A purely hosted service is usually covered by NIS2 instead.
   * - You only register MCP servers in the catalog
     - Every MCP server and companion package is a separate component with its
       own maintainer. List them in your SBOM and follow their updates.

What the project provides
-------------------------

These facts help a manufacturer that integrates mcprack with its due diligence:

- **Security updates** — fixes are released as new Debian packages in the
  VitexSoftware repository and installed with ``apt upgrade``. The package
  changelog (``/usr/share/doc/mcprack/changelog.Debian.gz``) lists every change.
- **Component inventory** — every dependency is a Debian package, so the SBOM
  comes from the package database (:doc:`sbom`).
- **Secure by default** — two-factor authentication for administrators, login
  throttling, a command and URL policy, pinned installs and a tamper-evident
  audit trail (:doc:`../security/overview`).
- **Security documentation** — :doc:`../security/internet-checklist` describes the
  configuration for an instance reachable from the internet.
- **Logging for incident handling** — the audit trail and its signed mirror tell
  you which accounts and servers an incident touched (:doc:`../concepts/audit`,
  :doc:`../security/audit-mirror`).

Relationship to the SBOM
------------------------

You cannot report or fix a vulnerability in a component you do not know you
ship. An up-to-date SBOM (:doc:`sbom`) is therefore the starting point for the
Art. 14 reporting duty and for the vulnerability handling requirements, and it is
worth keeping whether or not the CRA applies to you.

Reporting a vulnerability
-------------------------

Report a suspected vulnerability in mcprack privately to the upstream contact
named in ``/usr/share/doc/mcprack/copyright``, not in a public issue. Include the
version (``dpkg-query -W mcprack``), the steps to reproduce and the impact you
expect. Vulnerabilities in a registered MCP server belong to that server's
project.

If you are a manufacturer under the CRA and a vulnerability in mcprack is
actively exploited in your product, your own Art. 14 reporting duty applies; you
must also inform the project (Art. 13(6)).
