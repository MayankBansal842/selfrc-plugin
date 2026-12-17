---
name: bypass
description: Allow or turn off Bypass permissions mode for sessions started from your phone (selfrc). Usage - /selfrc:bypass on | off
argument-hint: on | off
allowed-tools: Bash(node:*)
disable-model-invocation: true
---
!`node "${CLAUDE_PLUGIN_ROOT}/hooks/selfrc.mjs" bypass "$ARGUMENTS"`

The output above is from the selfrc plugin. Relay it to the user briefly, as is. Don't run any other command.
