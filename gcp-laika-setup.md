# Laika — Google Cloud Project Setup

## Project Details

- **Project Name:** Laika
- **Console:** https://console.cloud.google.com
- **APIs Enabled:** Gmail API, Google Calendar API
- **OAuth Type:** Desktop App
- **Consent Screen:** External (Testing mode)

## Test Users

| Email | Role |
|---|---|
| admin@peakmentalitycoaching.com | Admin |
| tonjewynjones@gmail.com | User |

## OAuth Scopes

- `https://www.googleapis.com/auth/gmail.modify`
- `https://www.googleapis.com/auth/gmail.send`
- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/calendar`
- `https://www.googleapis.com/auth/calendar.events`

## CLI Tool

Using [gogcli](https://github.com/steipete/gogcli) (`gog`) for Gmail and Calendar access from the terminal.

### Setup Steps

1. Install: `brew install gogcli` (or build from source with Go 1.24+)
2. Import credentials: `gog auth credentials ~/path/to/client_secret_XXXX.json`
3. Authenticate each account:
   - `gog auth login --email admin@peakmentalitycoaching.com`
   - `gog auth login --email tonjewynjones@gmail.com`
4. Verify: `gog auth list`

### Usage Examples

```bash
# Gmail
gog gmail threads list --account admin@peakmentalitycoaching.com
gog gmail messages send --account admin@peakmentalitycoaching.com --to user@example.com --subject "Test" --body "Hello"

# Calendar
gog calendar events list --account admin@peakmentalitycoaching.com
gog calendar events create --account admin@peakmentalitycoaching.com --summary "Meeting" --start "2026-03-25T10:00:00" --end "2026-03-25T11:00:00"
```

## Notes

- App is in **Testing** mode — only test users listed above can authenticate
- To add more users: Console → APIs & Services → OAuth consent screen → Test users
- Refresh tokens are stored in the OS keychain
