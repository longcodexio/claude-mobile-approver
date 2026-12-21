# Claude Mobile Approver - Team Member Setup Guide

Use this guide to set up mobile approval for Claude Code on your own devices.

## What it does

- When Claude Code needs permission, your phone gets a push notification
- Approve or deny with one tap on your phone
- Works anywhere you have a network connection

---

## Prerequisites

Before you start, get the following from your administrator:
- **Server address**: `http://<server-address>:2586`
- **Your username**: (for example `alice`)
- **Your password**: (for example `Alice@2026`)
- **Your topic**: (for example `claude-approve-alice`)

---

## Information to confirm with your administrator

Ask your administrator for these values and note them here for the steps below:

| Item | Description | Your value |
|-------|------|-------|
| Server address | ntfy server IP or domain | `________________` |
| Username | Your login name | `________________` |
| Password | Your login password | `________________` |
| Topic | Notification channel name | `claude-approve-__________` |

**Example** (replace with your own values):
```
Server address: your-server.example.com
Username: alice
Password: YourPassword123
Topic: claude-approve-alice
```

---

## Step 1: Install the ntfy app on your phone

### iOS
1. Open the **App Store**
2. Search for **"ntfy"**
3. Install the app by Philipp C. Heckel

### Android
1. Open the **Play Store** or **F-Droid**
2. Search for **"ntfy"**
3. Install the app

---

## Step 2: Configure the ntfy app

### 2.1 Add the server

1. Open the **ntfy** app
2. Go to **Settings** (gear icon)
3. Tap **Add server**
4. Enter:
   - **Base URL**: `http://<server-address>:2586`
5. Tap **Save**

### 2.2 Log in

1. Tap the server you just added
2. Enter your credentials:
   - **Username**: (your username, for example `alice`)
   - **Password**: (your password)
3. Tap **Login**

### 2.3 Subscribe to your topic

1. On the main screen, tap **+** or **Subscribe**
2. Enter:
   - **Topic**: (your topic, for example `claude-approve-alice`)
3. **Important**: turn on **Instant delivery**
4. Tap **Subscribe**

### 2.4 Allow notifications (iOS)

1. Go to **Settings** → **Notifications** → **ntfy**
2. Turn on **Allow Notifications**
3. Turn on **Lock Screen**, **Notification Center**, and **Banners**
4. Turn on **Sounds**

### 2.5 Turn off battery optimization (Android)

1. Go to **Settings** → **Apps** → **ntfy** → **Battery**
2. Choose **Unrestricted**
3. Go to **Settings** → **Apps** → **ntfy** → **Battery** → **Battery optimization**
4. Set ntfy to **Don't optimize**

---

## Step 3: Configure your computer

### 3.1 Create the hook script

Create the directory:
```bash
mkdir -p ~/.claude/scripts
```

Create `~/.claude/scripts/ntfy-notify.sh` with the following content:

```bash
#!/bin/bash
# Claude Code remote approval script
# Important: replace the values below with your own credentials!

NTFY_SERVER="http://<server-address>:2586"
APPROVAL_SERVER="http://<server-address>:2587"
NTFY_USER="your-username"                 # <-- replace with your username
NTFY_PASS="your-password"                 # <-- replace with your password
NTFY_TOPIC="claude-approve-your-username" # <-- replace with your topic

# Generate a unique session ID
SESSION_ID="sess-$(date +%s)-$$"

# Read the hook input from stdin
INPUT=$(cat)

# Extract tool information
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // "unknown"')
TOOL_INPUT=$(echo "$INPUT" | jq -c '.tool_input // {}')
SUGGESTIONS=$(echo "$INPUT" | jq -c '.permission_suggestions // []')

# Build a description based on the tool type
case "$TOOL_NAME" in
    Bash)
        CMD=$(echo "$TOOL_INPUT" | jq -r '.command // ""')
        DESC="Run command: $(echo "$CMD" | cut -c1-50)"
        ;;
    Edit)
        FILE=$(echo "$TOOL_INPUT" | jq -r '.file_path // ""')
        DESC="Edit file: $FILE"
        ;;
    Write)
        FILE=$(echo "$TOOL_INPUT" | jq -r '.file_path // ""')
        DESC="Write file: $FILE"
        ;;
    Read)
        FILE=$(echo "$TOOL_INPUT" | jq -r '.file_path // ""')
        DESC="Read file: $FILE"
        ;;
    Glob)
        PATTERN=$(echo "$TOOL_INPUT" | jq -r '.pattern // ""')
        DESC="Find files: $PATTERN"
        ;;
    Grep)
        PATTERN=$(echo "$TOOL_INPUT" | jq -r '.pattern // ""')
        DESC="Search content: $PATTERN"
        ;;
    *)
        DESC="Tool: $TOOL_NAME"
        ;;
esac

# Create the approval request
curl -s -X POST "$APPROVAL_SERVER/request/$SESSION_ID" \
    -H "Content-Type: application/json" \
    -d "{
        \"tool\": \"$TOOL_NAME\",
        \"input\": $TOOL_INPUT,
        \"description\": \"$DESC\",
        \"suggestions\": $SUGGESTIONS
    }" > /dev/null 2>&1

# Build the approval URL
APPROVAL_URL="$APPROVAL_SERVER/$SESSION_ID"

# Send the notification
curl -s -u "$NTFY_USER:$NTFY_PASS" \
    -H "Title: 🤖 $DESC" \
    -H "Priority: high" \
    -H "Tags: claude" \
    -H "Click: $APPROVAL_URL" \
    -d "Tool: $TOOL_NAME" \
    "$NTFY_SERVER/$NTFY_TOPIC" > /dev/null 2>&1

# Poll for the decision (up to 5 minutes)
MAX_WAIT=300
WAITED=0

while [ $WAITED -lt $MAX_WAIT ]; do
    STATUS=$(curl -s "$APPROVAL_SERVER/check/$SESSION_ID" 2>/dev/null | jq -r '.status // "pending"')

    case "$STATUS" in
        approved)
            curl -s -X POST "$APPROVAL_SERVER/cleanup/$SESSION_ID" > /dev/null 2>&1
            jq -n '{
                hookSpecificOutput: {
                    hookEventName: "PermissionRequest",
                    decision: { behavior: "allow" }
                }
            }'
            exit 0
            ;;
        denied)
            curl -s -X POST "$APPROVAL_SERVER/cleanup/$SESSION_ID" > /dev/null 2>&1
            jq -n '{
                hookSpecificOutput: {
                    hookEventName: "PermissionRequest",
                    decision: { behavior: "deny", message: "Denied from phone" }
                }
            }'
            exit 0
            ;;
    esac

    sleep 2
    WAITED=$((WAITED + 2))
done

# Timeout - allow by default (change to deny for stricter security)
jq -n '{
    hookSpecificOutput: {
        hookEventName: "PermissionRequest",
        decision: { behavior: "allow" }
    }
}'
exit 0
```

**Important**: replace these values in the script:
- `your-username` → your actual username
- `your-password` → your actual password
- `claude-approve-your-username` → your actual topic

### 3.2 Make it executable

```bash
chmod +x ~/.claude/scripts/ntfy-notify.sh
```

---

## Step 4: Configure Claude Code

Edit `~/.claude/settings.json` and add the hooks configuration:

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/scripts/ntfy-notify.sh"
          }
        ]
      }
    ]
  }
}
```

If the file already exists, merge the `hooks` section into your existing settings.

---

## Step 5: Test

### 5.1 Test push notifications

Ask your administrator to send a test notification, or run:

```bash
curl -u "your-username:your-password" \
  -H "Title: 📱 Test" \
  -H "Priority: high" \
  -d "This is a test message" \
  "http://<server-address>:2586/claude-approve-your-username"
```

Your phone should receive the notification.

### 5.2 Test the full flow

1. Start Claude Code
2. Trigger a permission request (for example, ask Claude to run a bash command)
3. Your phone receives a push notification
4. Tap the notification to open the approval page
5. Tap **Approve** or **Deny**
6. Claude Code continues or stops based on your decision

---

## Quick reference

| Item | Value |
|-----|-----|
| ntfy server | `http://<server-address>:2586` |
| Approval server | `http://<server-address>:2587` |
| Your username | _(from your administrator)_ |
| Your password | _(from your administrator)_ |
| Your topic | `claude-approve-<username>` |

---

## Troubleshooting

### No push notifications on the phone
1. Check that you are logged in to the ntfy app
2. Check that you subscribed to your topic
3. Make sure **Instant delivery** is on for the subscription
4. Check the iOS/Android notification permissions

### Approvals have no effect
1. Check the approval server: `curl http://<server-address>:2587/health`
2. Check that the hook script is executable: `ls -la ~/.claude/scripts/ntfy-notify.sh`
3. Check your Claude Code settings.json

### Timeout errors
- The default timeout is 5 minutes
- Approve or deny before it expires

---

## Need help?

Contact your administrator.
