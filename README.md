# ULauncher Tailscale

A ULauncher extension that lightly wraps Tailscale to expose node IPs, turning Tailscale on/off, and switching profiles.

![](./.github/demo.png)

## Switching profiles

If you're logged in to more than one Tailscale account, the others are listed as "Switch to ..." below the status. You can type `switch`, `profile`, or the profile/tailnet name to find them. Use `tailscale login` to add another account.

This needs a version of Tailscale that supports `tailscale switch --list --json`. If switching fails with an access denied error, allow your user to control Tailscale with `sudo tailscale set --operator=$USER`.

## Notes

This extension is not affiliated with, endorsed by, or sponsored by Tailscale Inc. All trademarks and brand names belong to their respective owners.
