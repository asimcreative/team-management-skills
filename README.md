# Team Management Skills: 18 agent skills for managers and team leads who want better one-on-ones, specific feedback, real delegation and fair performance reviews

**Team Management Skills is a free, open-source collection of 18 agent skills for managers and team leads: one-on-one meetings, constructive feedback, delegation, team goals and OKRs, performance reviews, performance improvement plans (PIPs), promotion cases, conflict between team members and a first-90-days plan for new managers. Each skill is a SKILL.md file that teaches an AI agent what to ask first, the order of work, the traps and the checks for one management task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/team-management-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/team-management-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/team-management-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help with everyday management. They are not legal or HR advice. Rules on performance plans, warnings, dismissal, leave and consultation differ by country and company, so check your company policy and talk to HR or an employment lawyer before any formal step.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/team-management-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/team-management-skills --skill one-on-one-meeting
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/team-management-skills
/plugin install team-management-skills@team-management-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [career-growth-plan](skills/career-growth-plan/SKILL.md) | Runs a career conversation with a team member and turns it into a written growth plan with one or two focus areas, real stretch work, learning, and dates to review. |
| [delegation-brief](skills/delegation-brief/SKILL.md) | Helps a manager decide what to hand off, to whom, and with how much authority, then writes a clear delegation brief with the outcome, constraints, decision rights and check-in points. |
| [new-hire-onboarding-plan](skills/new-hire-onboarding-plan/SKILL.md) | Writes a manager's first-weeks plan for a new team member, covering the setup before day one, the first week, a 30-60-90 day plan with real early work, a buddy, and check-ins that catch problems early. |
| [new-manager-first-90-days](skills/new-manager-first-90-days/SKILL.md) | Plans the first three months for a manager taking over a team, whether newly promoted from within or hired from outside, with a listening tour, what to learn before changing anything, early wins, and how to handle former peers. |
| [one-on-one-meeting](skills/one-on-one-meeting/SKILL.md) | Sets up and runs recurring one-on-one meetings between a manager and a direct report, with a shared agenda the report owns, good questions, short notes and follow-through. |
| [performance-improvement-plan](skills/performance-improvement-plan/SKILL.md) | Drafts a fair, specific performance improvement plan with measurable expectations, support, check-in dates and clear outcomes, and checks it for vague or unfair terms before HR review. |
| [performance-review-writer](skills/performance-review-writer/SKILL.md) | Writes a fair, evidence-based performance review for a direct report, or a self-review, from notes, goals and examples, with a rating that matches the words and checks for recency and bias. |
| [promotion-case-builder](skills/promotion-case-builder/SKILL.md) | Builds a promotion case for a team member, or for oneself, by mapping real evidence to the next level's expectations, naming gaps honestly and preparing for the questions a promotion panel asks. |
| [skip-level-meetings](skills/skip-level-meetings/SKILL.md) | Plans and runs skip-level meetings, where a senior manager meets the people who report to their managers, to hear what is really happening without undermining the managers in between. |
| [specific-feedback-builder](skills/specific-feedback-builder/SKILL.md) | Turns a vague reaction into clear, specific feedback a person can act on, either to reinforce good work or to redirect a behavior, and plans when and how to say it. |
| [team-change-announcement](skills/team-change-announcement/SKILL.md) | Plans how a manager tells the team about a change, such as a reorganization, new priorities, a departure, a policy change or a cancelled project, with the order of who hears first, a message that leads with the facts, likely questions and follow-up. |
| [team-conflict-mediation](skills/team-conflict-mediation/SKILL.md) | Helps a manager handle a conflict between two team members, from deciding whether to step in, through separate listening conversations, to a joint meeting with agreed behaviors and a follow-up date. |
| [team-goal-setting](skills/team-goal-setting/SKILL.md) | Sets a small number of team goals for a quarter or half-year, written as outcomes with measures, linked to company priorities, with owners and a simple way to track progress. |
| [team-meeting-cadence](skills/team-meeting-cadence/SKILL.md) | Audits a team's recurring meetings and designs a lighter set of rituals, such as a daily check-in, weekly team meeting, planning and review, with a clear purpose, owner, length and written alternative for each. |
| [team-retrospective](skills/team-retrospective/SKILL.md) | Plans and facilitates a team retrospective after a sprint, project, launch or rough patch, with a format chosen for the situation, safe ways for quiet people to speak, and a short list of owned actions that actually get done. |
| [team-workload-check](skills/team-workload-check/SKILL.md) | Checks whether a team is overloaded or heading for burnout by looking at work in progress, after-hours patterns, who carries the load and what people say, then plans what to stop, defer or rebalance. |
| [underperformance-conversation](skills/underperformance-conversation/SKILL.md) | Prepares a manager for a conversation about a performance gap that has lasted more than a moment, such as missed deadlines, low quality, repeated mistakes or behavior that affects the team. |
| [working-agreements](skills/working-agreements/SKILL.md) | Facilitates a session where a team writes its own working agreements, such as response times, meeting norms, how decisions are made, code or document review, focus hours and how disagreements are handled, and keeps them alive afterwards. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My one-on-ones have turned into status updates. | [one-on-one-meeting](skills/one-on-one-meeting/SKILL.md) |
| I need to tell someone their work is not good enough, and I don't know how to say it. | [specific-feedback-builder](skills/specific-feedback-builder/SKILL.md) |
| I'm doing everything myself and my team keeps coming back to me for decisions. | [delegation-brief](skills/delegation-brief/SKILL.md) |
| Review season is here and I have a pile of notes for each person. | [performance-review-writer](skills/performance-review-writer/SKILL.md) |
| Two people on my team can't work together anymore. | [team-conflict-mediation](skills/team-conflict-mediation/SKILL.md) |
| I just got promoted and now I manage my former teammates. | [new-manager-first-90-days](skills/new-manager-first-90-days/SKILL.md) |

## Who it is for

For first-time managers, team leads, founders with their first hires and experienced managers who want a second pair of eyes before a hard conversation. You get skills that prepare one-on-ones and career talks, turn vague reactions into feedback people can act on, write delegation briefs and team goals, draft fair reviews and promotion cases, plan underperformance and conflict conversations, and design meetings and working agreements the team chooses. The agent drafts and checks; it never sends messages, changes calendars or submits HR documents without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the one-on-one-meeting skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How often should a manager have one-on-ones with direct reports?

Weekly or every two weeks is common, usually for about 30 minutes. Weekly suits new hires, new managers and times of change; much less often and the meeting tends to become a catch-up of stale news.

### How do I give constructive feedback to an employee?

Describe one specific moment, the behavior you saw and its effect, then make one clear request or ask a question. Give it soon and in private, avoid labels about character, and listen to their view before deciding what happened.

### What should a performance improvement plan (PIP) include?

Measurable expectations, the support the company will give, start and end dates with check-in dates, and the possible outcomes. It should follow earlier documented feedback, go through your HR process, and respect the employment rules where you work.

### How do I delegate without micromanaging?

Describe the outcome rather than the method, say plainly how much decision authority comes with the task, and agree check-in points in advance. Between check-ins, let the person work, and answer their questions with "what do you suggest?" first.

### What should a new manager do in the first 90 days?

Listen first: hold a one-on-one with every report and meet key partners before changing anything. Then pick one or two early wins the team asked for, agree priorities with your own boss, and hand off most of your old individual work.

### How many OKRs or goals should a team have?

Two or three for most teams. Each should describe an outcome with a few measures that have a starting value and a target, and the plan should list what the team will not do this period.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/team-management-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
