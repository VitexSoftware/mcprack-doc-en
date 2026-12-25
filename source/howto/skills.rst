Agent Skills
============

Besides MCP servers and the recommended LLM, mcprack can hand out **Agent
Skills** - directories with a ``SKILL.md`` that teach an agent how to do a task.
The ``mcprack-sync-*`` tools write the skills you selected into your agent's own
skills directory.

Administrator: offer skills
---------------------------

mcprack reads skills from ``SKILLS_DIR`` (default ``/usr/share/agent-skills``,
filled by the ``agent-skills`` package). Nothing is offered until it is enabled
under **Admin -> Agent Skills**. The web chat offers only enabled skills too.

With Ansible, see ``mcprack_skills_dir`` and ``mcprack_agent_skills_install``
of the ``vitexsoftware.mcprack.app`` role.

User: pick and sync
-------------------

Tick the skills you want on the **Skills** page, then sync as usual:

.. code-block:: console

   $ mcprack-sync-claude --claude-code sync

.. list-table::
   :header-rows: 1

   * - Tool
     - Skills directory
   * - ``mcprack-sync-claude --claude-code``
     - ``~/.claude/skills``
   * - ``mcprack-sync-cline``
     - ``~/.cline/skills`` (``$CLINE_DIR/skills``)
   * - ``mcprack-sync-codex``
     - ``~/.agents/skills``
   * - ``mcprack-sync-cursor``
     - ``~/.cursor/skills``
   * - ``mcprack-sync-hermes``
     - ``~/.hermes/skills`` (``$HERMES_HOME/skills``)
   * - ``mcprack-sync-omp``
     - ``~/.omp/agent/skills`` (per profile)
   * - ``mcprack-sync-vibe``
     - ``~/.vibe/skills`` (``$VIBE_HOME/skills``)
   * - ``mcprack-sync-vscode``
     - ``~/.copilot/skills``

Claude Desktop takes skills through its own UI, so without ``--claude-code``
none are written.

``sync --dry-run`` shows what would change, ``sync --no-skills`` skips skills and
``--skills-dir PATH`` writes elsewhere. A skill directory you made yourself is
reported as ``conflict (kept local)`` and never touched; only skills mcprack put
there are updated or removed.

Scripts
-------

A script in a skill is a program your agent may run on your machine, so by
default only text files are synced. This also covers a ``SKILL.md`` that
declares hooks or allowed tools, or injects command output. To accept scripts on
a machine:

.. code-block:: console

   $ mcprack-sync-claude configure --url https://mcprack.example.com --allow-skill-scripts

``configure`` rewrites the whole settings file, so give it the same options as
the first time. Turn this on only for a mcprack whose administrator you trust to
run programs on your computer.

Checks on the client
--------------------

The client verifies paths, sizes and checksums of every file. If anything does
not fit, no skill is written and the sync ends with exit code 3. A mcprack older
than 1.13 offers no skills; the rest of the sync works as before.
