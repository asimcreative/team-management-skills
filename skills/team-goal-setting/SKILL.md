---
name: team-goal-setting
description: Sets a small number of team goals for a quarter or half-year, written as outcomes with measures, linked to company priorities, with owners and a simple way to track progress. Covers OKR-style objectives and key results without the jargon. Use when someone asks "help me set team goals", "write OKRs for my team", "quarterly goals", "what should my team focus on", "our goals are just a task list", or needs to plan the next quarter.
license: MIT
---

# Team Goals and OKRs

Team goals exist so that people can make good decisions without asking the manager: when two pieces of work compete, the goals say which wins. That only works if there are few goals, each describes a change in the world rather than a pile of tasks, and everyone can say them from memory. This skill drafts goals of that kind and checks them before the team commits.

## What to gather

- The company's or department's priorities for the period, in their own words.
- What the team owns: products, services, processes, customers.
- Last period's goals and how they ended. Missed goals often reveal a capacity or dependency problem that will repeat.
- Work already committed: regulatory deadlines, promised features, maintenance, on-call load.
- Team size and how much time is really free after the committed work.
- Who must approve the goals, and by when.

## From tasks to outcomes

A goal describes a result someone would notice. Activity is how the team gets there.

| Task-style (avoid as a goal) | Outcome-style |
| --- | --- |
| Launch the new help center | Customers find answers without contacting support |
| Hire two engineers | The team can run on-call without anyone covering more than one week in four |
| Run five webinars | More webinar attendees start a trial and become paying customers, measured against the current rate |
| Refactor the billing service | Billing changes ship without a production incident |

## Add measures

For each outcome, write two to four measures. Good measures:

- Can be checked by someone outside the team.
- Have a starting value. If the team does not know the current number, the first measure may be "establish the baseline by week 3".
- Have a target the team believes is a stretch but possible. Ask the team, do not set targets alone.
- Mix leading signs (early, controllable) with lagging results.
- Do not reward the wrong thing. "Tickets closed" can be raised by closing tickets badly. Pair it with a quality measure such as reopen rate.

Use the team's real numbers only. Where a figure is missing, leave a clear placeholder for the user to fill.

A worked example with hypothetical numbers: say the help desk report shows 2,000 tickets a month, and 400 of them ask questions the help center already answers. That is 20% of tickets. A measure of "how-to tickets from 400 to 250 a month by end of quarter" is a 37.5% cut in that category and 7.5 points of total volume (from 20% to 12.5%). Pair it with a quality measure, such as the help center search success rate, so the number cannot fall just because the contact form got harder to find.

## Draft format

```text
Period:            Team:
Company priority this supports:

Goal 1: (outcome in one sentence)
  Measure: from [current] to [target] by [date]   Owner:
  Measure:                                          Owner:
  Main bets: (two or three pieces of work we think will move it)

Goal 2: ...

Not doing this period: (explicit list)
Committed work outside the goals: (maintenance, on-call, deadlines)
```

The "not doing" list is as important as the goals. It is what lets people say no.

## How many

Two or three goals for most teams. A fourth is a sign that priorities were not chosen. If every stakeholder's request turned into a goal, go back to the company priorities and pick.

## Run the session with the team

1. Share the company priorities and the constraints before the meeting.
2. Ask each person to write candidate outcomes on their own first, to avoid the loudest voice setting the list.
3. Group the ideas, discuss, and pick by asking: which of these would matter most if it were the only thing we did?
4. Draft measures together. Argue about the targets now, not at the end of the quarter.
5. Agree owners and the review rhythm.

## Track without bureaucracy

- Update each measure every two weeks or monthly, in one shared place.
- Use a simple confidence mark: on track, at risk, off track, with one sentence of why.
- Discuss at-risk goals early in a team meeting; decide to add effort, change approach or accept the miss.
- At the end, score honestly. A team that hits every goal every time is probably setting safe targets.

## Should goals affect pay?

Tying individual bonuses directly to stretch goals tends to make people set easy targets. Many teams keep goal scores separate from performance ratings and use them as one input among several. The company's policy decides this; ask the user.

## Before publishing

The agent drafts goals, measures and the session plan. It shows the draft to the manager and waits for their OK before posting goals to a shared tool, messaging the team or sending them to leadership.
