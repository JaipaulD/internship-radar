# Internship Radar

I built Internship Radar to bring scattered internship postings into one place each morning. It searches job boards, career sites and student club accounts, adds results to a shared tracker and sends a phone alert. I designed the three stages, reviewed their output and changed what the agents could do after seeing how they failed in use.

## How a morning run works

| Stage | What the agent does |
| --- | --- |
| Find postings | A cloud agent searches job boards for opportunities. |
| Check listings | A browser agent uses my signed-in LinkedIn session, checks about 15 career sites and 30 club accounts, and opens listing links for verification. New entries go to a shared tracker with a run log. |
| Notify the reviewer | A third agent sends a phone alert. I review the tracker and choose which opportunities to pursue. |

## Three things I changed after testing

| What I observed | What I changed | A check I would repeat |
| --- | --- | --- |
| Six links marked “verified” were dead when I opened them. | I required the agent to open each listing in a browser and check the link before marking it verified. | Give the workflow a dead link and check that it stays unverified. |
| A new run overwrote edits I had made in the tracker. | I limited the agent to appending new entries. Existing rows and my notes stay under human control. | Edit an existing row, run the workflow again and check that the edit survives. |
| The agent filtered out postings before I had a chance to see them. | I moved the final screening decision back to the person reviewing the tracker. | Include a valid posting outside my usual preferences and check that I still get to review it. |

## What I learned

The phone alert was the easy part to judge. It either arrived or it didn’t. The harder problems were in the tracker. A row could look trustworthy even when its link was dead, and I couldn’t evaluate an opportunity the agent had already discarded. I now ask what evidence belongs behind a status, what an agent needs permission to change and which decisions I want to make myself.

Jaipaul Dhaliwal
