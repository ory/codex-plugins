---
description: Update the Ory plugin to its latest release, keeping the existing configuration.
---

# Update the Ory Plugin

Install the latest release of the Ory plugin for this harness. The update keeps
the existing Ory configuration (project URL, sign-in, Agent Security
connection) and reinstalls the plugin the same way it was installed.

Ask the user to confirm before running it, then run:

```bash
npx -y -p @ory/codex@latest ory-codex update
```

Hook-based harnesses pick up the new version on the next tool call. Harnesses
that load the plugin in-process pick it up in the next session; tell the user to
restart the session.

To see the version that is installed now, run:

```bash
npx -y -p @ory/codex ory-codex status
```

Set `ORY_PLUGIN_UPDATE_CHECK=0` to turn off the daily update check and its
session-start notice.
