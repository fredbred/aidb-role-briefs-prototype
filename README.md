# AIDB Role Briefs Prototype

Turn AI Daily Brief episodes into role-specific artifacts people can actually
bring into work.

This is an unofficial prototype for the AIDB Growth Engineer application. It is
not an official AIDB artifact and does not imply endorsement by AIDB.

The core idea is simple: most AI news content stops at commentary. AIDB can go
one step further by packaging the week's strongest signal into artifacts that
help a specific person act.

## Concept

**AIDB Weekly Role Briefs**

Each week, the latest AIDB episodes are combined into a few shareable assets:

- **CEO / Founder:** a five-slide decision and risk brief.
- **Engineer / Technical Lead:** an implementation infographic or checklist.
- **Manager / AI Champion:** a meeting memo with a 20-30 minute team exercise.
- **Agent / Knowledge Base:** a Markdown packet that can be dropped into a
  team agent or internal knowledge system.

Each artifact includes:

- what changed;
- why this role should care;
- source links;
- one concrete experiment;
- one "do not overreact" note;
- a lightweight feedback prompt for Company Champions.

## Why This Could Grow AIDB

People do not share AI content just because it is interesting. They share it
when it helps them look useful, prepared, and credible to a specific audience.

The growth loop:

```text
AIDB episodes
   -> role-specific artifact
   -> concrete workplace experiment
   -> Company Champion feedback
   -> better next brief
   -> more sharing inside companies
```

This makes AIDB easier to bring into meetings, Slack channels, internal AI
groups, team retros, and leadership conversations.

## Prototype Inputs

This prototype uses recent May 2026 AIDB episodes:

- [The Best Way to Talk to Your Agents](https://aidailybrief.beehiiv.com/p/the-best-way-to-talk-to-your-agents)
- [RIP Golden Age of Agent Experimentation 2026-2026](https://aidailybrief.beehiiv.com/p/rip-golden-age-of-agent-experimentation-2026-2026)
- [Google's Big AI Test Comes Next Week](https://aidailybrief.beehiiv.com/p/google-s-big-ai-test-comes-next-week)

## Prototype Outputs

- [Weekly Role Brief](weekly-role-brief.md)
- [CEO Five-Slide Brief](outputs/ceo-5-slide-brief.md)
- [Engineer Implementation Card](outputs/engineer-implementation-card.md)
- [Manager Field-Test Memo](outputs/manager-field-test-memo.md)
- [Generation Prompt](prompts/generate-role-briefs.md)

## What I Would Test First

I would manually ship three role briefs to a small group of Company Champions
and measure:

- copies;
- downloads;
- forwards;
- replies;
- meeting use;
- whether someone runs the suggested field test;
- what they say was wrong, useful, or surprising.

The goal is not to create more content. The goal is to learn which artifacts
make listeners want to bring AIDB into their organization.
