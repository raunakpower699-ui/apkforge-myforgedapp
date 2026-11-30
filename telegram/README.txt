Telegram management can be added as a server-side control channel.

Security requirements:
- Keep bot token server-side, never in Sketchware APK/source.
- Verify Telegram user ID against an authorized owner ID.
- Reject unknown users.
- Do not transmit SMS bodies or notification contents.
- Management actions should be limited to device configuration/status.
