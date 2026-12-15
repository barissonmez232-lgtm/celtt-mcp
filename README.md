<p align="center"><a href="https://celtt.com/?utm_source=github"><img src="logo.png" width="96" alt="Celtt"></a></p>

<h1 align="center">Celtt MCP</h1>

<p align="center">Let your AI assistant <b>read</b> your health data in Celtt and <b>add</b> new results and reminders for you, from Claude, Cursor and any other MCP client.</p>

## What you can do

Ask in plain language. Your assistant calls Celtt for you.

**Read**
- "Which of my lab values are out of range?"
- "Show my ferritin results since January and tell me the trend."
- "What should I ask my doctor? Check my labs and timeline first."

**Write**
- "Add today's vitamin D result: 31 ng/mL, range 30–100."
- "Remind me to repeat my TSH test on 2027-03-01."

You stay in control. The assistant is instructed to ask you before it adds anything, and it only writes what you tell it. It never guesses a value.

## Tools

| Tool | What it does for you | Needs |
|---|---|---|
| `list_lab_tests` | Overview of all your tests: latest value, unit, reference range, how many results you have | read (always on) |
| `get_lab_results` | Your individual results, newest first. Filter by test name (`ferritin`) or date range | read (always on) |
| `get_insights` | Flags your latest out-of-range values and values moving steadily in one direction, so you do not have to ask | read (always on) |
| `get_timeline` | One chronological view: labs, document titles, treatments, reminders and your current medication | **Timeline** permission |
| `add_lab_result` | Adds one lab result: test name, value, date, optional unit and reference range. Skips exact duplicates | **Write** permission |
| `add_reminder` | Adds a follow-up reminder: title, date, optional notes and category (`medication`, `imaging`, `lab_test`, `doctor_checkup`, `treatment_followup`) | **Write** permission |

There is also a ready-made prompt, `health_review`: it scans your findings and timeline and returns a prioritized list of questions for your doctor. It does not diagnose or recommend medication.

## Permissions

You choose what each key may do when you create it. You can make several keys, for example a read-only one for one app and a read and write one for another.

| Permission | Allows | Default |
|---|---|---|
| Read labs | `list_lab_tests`, `get_lab_results`, `get_insights` | on |
| Timeline | `get_timeline` | off |
| Write | `add_lab_result`, `add_reminder` | off |

Write is **add only**: an assistant can add records but cannot edit or delete anything, and is limited to 50 additions per 24 hours. Records added this way are marked as coming from MCP.

## Set up in 3 steps

1. Sign in at [celtt.com](https://celtt.com/?utm_source=github) and add your lab results.
2. Open **Settings → Data → MCP**, tick the permissions you want and create a key. It is shown once, so copy it.
3. Add Celtt to your client. For Claude Code:

```bash
claude mcp add --transport http celtt https://api.celtt.com/api/mcp \
  --header "Authorization: Bearer $CELTT_MCP_KEY"
```

Other clients: add a remote MCP server with the URL and the header below.

| | |
|---|---|
| Endpoint | `https://api.celtt.com/api/mcp` |
| Turkey data region accounts | `https://api-tr.celtt.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth header | `Authorization: Bearer celtt-mcp-…` |
| Registry name | `com.celtt/health` |

This repository holds documentation only. The server is hosted by Celtt.

## Security and privacy

- Keys are stored hashed, expire after 90 days, can be revoked at any time, and you can have up to 5 active
- Every tool call is logged and visible to you in Celtt
- Only your own account data is reachable with your key
- **Your MCP client sends what it reads to its own model provider.** Connect only a client you trust with health data
- Never commit your key to a repository or paste it into a chat

Celtt is not a medical device and does not diagnose or treat. Talk to your doctor about your results.
