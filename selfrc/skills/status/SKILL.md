---
name: status
description: Show whether this computer is connected to your phone (selfrc)
allowed-tools: Bash(node:*)
disable-model-invocation: true
---
!`node "${CLAUDE_PLUGIN_ROOT}/hooks/selfrc.mjs" status`

The output above is from the selfrc plugin. Relay it to the user briefly, as is. If it says this computer isn't set up, mention `/selfrc:setup`. Don't run any other command.
