# Internship Radar

I built Internship Radar to bring scattered internship postings into one place each morning. It searches job boards, career sites and student club accounts, adds results to a shared tracker and sends a phone alert. I designed the three stages, reviewed their output and changed what the agents could do after seeing how they failed in use.

## How a morning run works

| Stage | What the agent does |
| --- | --- |
| Find postings | A cloud agent searches job boards for opportunities. |
| Check listings | A browser agent uses my signed-in LinkedIn session, checks about 15 career sites and 30 club accounts, and opens listing links for verification. New entries go to a shared tracker with a run log. |
| Notify the reviewer | A third agent sends a phone alert. I review the tracker and choose which opportunities to pursue. |

## How it connects

Each stage reaches outside tools through MCP connectors, and each connection is limited to what that stage needs.

| Connection | What it's used for | What it's allowed to do |
| --- | --- | --- |
| Tracker sheet (connector) | New postings and a run log for every scan | Add new rows only. Existing rows, statuses and my notes are off-limits. |
| Gmail (connector) | Job-alert emails from job boards | Read only. Nothing is sent, labelled or deleted. |
| Browser on my laptop (through the Claude desktop app) | LinkedIn, career sites, club Instagram accounts, opening each link to verify it | Reads pages with my signed-in sessions. Final decisions stay with me. |
| Scheduled tasks and push notifications | Runs the three stages in order each morning and sends the alert | Sends to my phone only. |

## Three things I changed after testing

| What I observed | What I changed | Evaluation I re-run |
| --- | --- | --- |
| Six links marked “verified” were dead when I opened them. | I required the agent to open each listing in a browser and check the link before marking it verified. | Give the workflow a dead link and check that it stays unverified. |
| A new run overwrote edits I had made in the tracker. | I limited the agent to appending new entries. Existing rows and my notes stay under human control. | Edit an existing row, run the workflow again and check that the edit survives. |
| The agent filtered out postings before I had a chance to see them. | I moved the final screening decision back to the person reviewing the tracker. | Include a valid posting outside my usual preferences and check that I still get to review it. |

## What I learned

The phone alert was the easy part to judge. It either arrived or it didn’t. The harder problems were in the tracker. A row could look trustworthy even when its link was dead, and I couldn’t evaluate an opportunity the agent had already discarded. I now ask what evidence belongs behind a status, what an agent needs permission to change and which decisions I want to make myself.

## If I built this inside a company

- **Least access by default.** Every connection starts read-only, and write access is limited to the one action a stage needs, like adding a row.
- **Approved accounts, not personal sessions.** The browser stage uses my own signed-in accounts, which is fine for a personal tool. Inside a firm it would use approved connectors and service accounts.
- **A log a reviewer can trust.** The run log already records what each scan found. I would add which stage changed which row and why.
- **Evaluations before every change.** The three evaluations above become fixed test cases that run before a new version goes live.
- **People keep the decisions that matter.** The agents find and check. A person decides what to act on.

Jaipaul Dhaliwal
