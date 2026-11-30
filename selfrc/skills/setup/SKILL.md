---
name: setup
description: Use this computer from your phone (opens the selfrc setup page)
allowed-tools: Bash(node:*)
disable-model-invocation: true
---
!`node "${CLAUDE_PLUGIN_ROOT}/hooks/selfrc.mjs" setup`

The output above is from the selfrc plugin: it opened a setup page in the user's browser (or says what went wrong). In one or two short sentences, tell the user to finish there (or relay the error). Don't run any other command and don't open the link yourself.
