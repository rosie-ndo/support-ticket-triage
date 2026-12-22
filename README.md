![Support ticket triage](docs/cover.svg)

# Support ticket triage

A Claude skill for support teams. Paste in a customer ticket and it tells you what kind of problem it is, how the customer is feeling, what to check and what to do next, then drafts the internal note, the reply and (for bugs) the bug report.

It never sends anything. A person reviews every word.

## The problem it solves

Busy support teams lose time and goodwill in the same places:

- how-to questions get logged as bugs, and bugs get answered with "clear your cache",
- the customer is asked for something they already gave,
- an unhappy customer is spotted only after they complain to someone senior,
- bug reports reach developers without steps to reproduce.

## How it works

![Who does what: Claude reads and drafts, a person checks and sends](docs/how-it-works.svg)

## What it does

For each ticket:

- **Type:** bug, feature request, how-to, account or access, or not enough information.
- **Urgency:** urgent or normal, with the reason.
- **Customer mood:** calm, frustrated or at risk, quoting the words that show it. At-risk customers go to the team lead.
- **Next step:** answer now, ask for information (at most three things), raise a bug, log a feature request or escalate, and who owns it.
- **What to check** before replying, with assumptions marked "Not yet confirmed".
- **Drafts:** an internal note, a customer reply that promises no fix dates, and a bug report with steps to reproduce.

It also keeps personal details out of notes and bug reports, and treats privacy concerns as urgent.

## Examples

- [A frustrated customer with a bug](examples/frustrated-customer-bug.md): spots the risk, raises the bug and offers a workaround.
- [A how-to question that looks like a feature request](examples/how-to-question.md): answers with steps instead of logging a feature nobody needs.

## Decisions I made

- **It never sends anything.** A person reviews every note and reply. A wrong answer sent to an unhappy customer costs more than the time saved.
- **Flag the customer's mood, not just the problem.** A simple fix can still need the team lead if the customer is about to complain to someone senior. It quotes the words, so the person can judge for themselves.
- **Mark guesses as "Not yet confirmed".** It cannot see your product or other tickets, so it says what it is assuming instead of sounding certain.
- **No fix dates in replies.** Promising a date support does not control damages trust when it slips.

## Limits

- It works from pasted text only. It cannot check your product, your known issues or other customers' tickets. The person must do the checks it lists.
- It can mistake a how-to question for a bug, or the reverse, when the ticket is unclear. It says so when it is unsure.
- Check your organisation's rules before pasting real customer tickets into any AI tool.

## Install

### Claude Code

Copy the `skills/support-ticket-triage` folder into your personal skills folder:

- Windows: `C:\Users\<you>\.claude\skills\`
- Mac or Linux: `~/.claude/skills/`

Then paste a ticket and ask Claude to "triage this ticket".

### Claude.ai or the Claude desktop app

Zip the `support-ticket-triage` folder, then upload it under **Settings**, **Capabilities**, **Skills**.

## Make it yours

Open `SKILL.md` and edit **Settings you can change** at the top: your product name, who to escalate to, your reply tone and what counts as urgent.

Before pasting real tickets into any AI tool, check your organisation's rules on customer data.

## Licence

MIT. Use it, change it, share it.
