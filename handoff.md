# Incident Agent rename

The public project and Python distribution now use `incident-agent`. New builds produce `incident_agent` wheels. Source installs use https://github.com/Isaac12x/incident-agent. Stable installs prefer a renamed wheel and accept the published `incident_harness` wheel from v0.4.3.

Existing installations keep their configuration, state directories, service units, and plug-in entry-point group. The README covers the one-time installer step for an older client and cleanup of the legacy uv tool record.

Verified the real v0.4.3 wheel in isolated uv tool directories. Installing the old wheel, switching to the renamed source, then switching back to the published release all produced a working CLI. Both distributions expose the same command. Removing the inactive tool record can remove that shared command, so rerun the installer after cleanup.
