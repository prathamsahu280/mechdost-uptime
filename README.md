# MechDost uptime watchdog

Every 5 minutes GitHub Actions checks that the MechDost website and API answer. After 2 failed rounds in a row it sends an alert by WhatsApp and email (recipients and keys are encrypted repository secrets), repeats every 6 hours while the outage lasts, and sends one "resolved" message when everything answers again. Logs show counts only, never numbers or addresses.

The script is copied from the main repository (`.github/scripts/ops-watchdog.mjs`); change it there first.
