---
name: sentry-query
description: Use when user asks to query Sentry errors by user ID, check user error history, or investigate Sentry issues for a specific player/user.
---

# Sentry User Error Query

Query Sentry errors for a specific user by their user ID.

## Prerequisites

- Environment variable `SENTRY_AUTH_TOKEN` must be set
- Organization: `matching-story`
- Project: `matching-story`

## Usage

When user provides a numeric user ID, run:

```bash
curl -s "https://sentry.io/api/0/organizations/matching-story/issues/?query=user.id:{USER_ID}&limit=20&sort=date" \
  -H "Authorization: Bearer $SENTRY_AUTH_TOKEN" | python3 -c "
import sys,json
data=json.load(sys.stdin)
if not isinstance(data, list):
    print('Error:', json.dumps(data, indent=2)); sys.exit(1)
if not data:
    print('No errors found for this user.'); sys.exit(0)
print(f'Found {len(data)} issues for user ID {sys.argv[1]}:')
print()
for i in data:
    print(f\"[{i.get('shortId')}] {i.get('title')}\")
    print(f\"  Link:     {i.get('permalink')}\")
    print(f\"  LastSeen: {i.get('lastSeen')}\")
    print(f\"  Count:    {i.get('count')}\")
    print(f\"  Level:    {i.get('level','unknown')}\")
    print()
" {USER_ID}
```

Replace `{USER_ID}` with the actual numeric user ID.

## Output Format

For each issue, display:
- **Short ID** — Sentry issue identifier (e.g. MATCHING-STORY-CB5)
- **Title** — Error message summary
- **Link** — Direct link to Sentry issue page
- **LastSeen** — When this error last occurred for this user
- **Count** — Total occurrence count
- **Level** — Error severity level

## Optional: Query Single Event Detail

To get the full stack trace of a specific issue:

```bash
curl -s "https://sentry.io/api/0/issues/{ISSUE_ID}/events/?limit=1&query=user.id:{USER_ID}" \
  -H "Authorization: Bearer $SENTRY_AUTH_TOKEN" | python3 -c "
import sys,json
data=json.load(sys.stdin)
if isinstance(data, list) and data:
    e = data[0]
    print('Event:', e.get('eventID'))
    print('Title:', e.get('title'))
    print('Timestamp:', e.get('dateCreated'))
    entries = e.get('entries', [])
    for entry in entries:
        if entry.get('type') == 'exception':
            for val in entry.get('data',{}).get('values',[]):
                print(f\"\\nException: {val.get('type')}: {val.get('value')}\")
                frames = val.get('stacktrace',{}).get('frames',[])
                for f in frames[-5:]:
                    print(f\"  {f.get('filename')}:{f.get('lineNo')} in {f.get('function')}\")
"
```

## Common Mistakes

- **Token not set**: Ensure `SENTRY_AUTH_TOKEN` is exported in your shell profile
- **User ID format**: Must be the numeric ID your project reports to Sentry, not email or username
- **No results**: User may have `user.id: 0` if SDK not configured properly — check with the dev team
