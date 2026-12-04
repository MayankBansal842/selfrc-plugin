---
name: pair
description: Add a phone or another device to selfrc (opens a page with a QR code to scan)
allowed-tools: Bash(node:*)
disable-model-invocation: true
---
!`node "${CLAUDE_PLUGIN_ROOT}/hooks/selfrc.mjs" pair`

The output above is from the selfrc plugin: it opened a page in the user's browser with a QR code for the new device (or says what went wrong). In one or two short sentences, tell the user to scan it with the new device and compare the safety number (or relay the error). Don't run any other command and don't open the link yourself.
