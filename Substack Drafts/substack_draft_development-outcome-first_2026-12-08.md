<!--
Status: Draft v1 -- 30 Nov 2026, retargeted to 8 Dec on 1 Dec ("four weeks" -> "five weeks"). Not panelled. Not scheduled.
Section: Changing Management
Function: DEVELOPMENT, part 1 of a several-week arc (week 1 = outcome + design principles, no code)
Thread: Adoption and Change -- the function-by-function run (support 3 Nov; development from 1 Dec)
Builds on: Tue 3 Nov "The First Conversation" (the three checks become this build's acceptance criteria); Sat 31 Oct Duet piece (Grok Bot, two chiefs of staff, Projects in Claude Code)
Date: Tue 8 Dec 2026 (moved from Tue 1 Dec on his word, 1 Dec: publishing restarts 8 Dec)
TUESDAY GATE: PASS (per week-plan_2026-11-30.md) -- manager's act: agree the outcome and the principles with the dev lead before any code, then hand both to two bots and one Claude Project over all four parts.
-->

<!--
DELIBERATELY AVOIDED
- From 3 Nov (First Conversation): head chef / new cook / the pass / tasting / recipe book; "run it on last week"; "grade separately, then compare"; "the lead writes the checks; you ask the questions"; the "twenty checks is a policy document" move (the five-principle ceiling is argued on a different reason); the PTM story and the Brady Bunch screen; "Next week, a different desk" header; the CAN'T TELL "take it back to the lead" close-out line. The three checks appear as a bookend only (they become the acceptance criteria), not as the controlling image.
- From the Duet piece (31 Oct): band / singer / rhythm section / bass player / house parties; the CLAUDE.md gloss wording; the starter-brief prompt text; Brigid, Freya, Artie and the design team bot are not mentioned.
- Also avoided per plan: "blast radius"; any description of how his shop defends anything (the security broker is described only as an existing component the build has to work with).
- Controlling image: movers (crew, labelled boxes, floor plan, the garage). Grepped Oct-Nov published/scheduled for "mover", "moving company": no hits.
- No industry statistics. No PR-volume or merge-rate figures (the Anthropic figures in ai_brief_2026-10-23.md are secondary and were left out).

SOURCES USED
- References/research_sat24-duet-projects-grok_2026-10-23.md (primaries read 23 Oct), via the published Duet piece: two products called Projects (classic chat folder vs the agentic one in Claude Code); "A project belongs to one user. You can't share a project."; Grok Premium at $30/month is his tier. The text dates the Projects claim to October. RE-CHECK before scheduling: the Claude Code Projects beta said Team/Enterprise and sharing "will follow"; if that has shipped, the caution sentence changes.

OPEN [YOUR TAKE]
5. (added 1 Dec) The support-rubric callback the 3 Nov Note promised for "next week".
1. The real build, anonymised (what the dashboard is for, customer type, what it replaces).
2. What PR PM and PR Dev actually do in his setup, where they sit, and what each got wrong first.
3. His first three to five design principles (five proposals inside the marker, not in the body).
4. The moment the outcome conversation changed what got built.

OTHER NOTES FOR LARS
- "PR PM and PR Dev are on the coding side of my Grok Bot setup" is inferred from the 31 Oct piece's coding chief of staff; marker 2 asks where they actually sit.
- The bot role descriptions follow your 30 Nov direction; "neither bot merges anything" is written as part of the proposal, not as a claim about your setup.
- Contractions: zero in drafter exposition. "CAN'T TELL" kept as the label from 3 Nov.
-->

# The Outcome Comes First

*Coding agents made code cheap. Before your team writes any of it, the manager and the dev lead need to agree what the build is for, and the few principles that let anyone, human or bot, say no to a pull request.*

Code got cheap this year. Agreeing what the code is for did not get any cheaper.

Think about hiring movers. Book a crew of four, label every box with the room it belongs in, tape a floor plan to the front door, and the crew moves the house in a day; the next morning you find the coffee maker on the first try. Book a crew of twelve, skip the labels and the floor plan, and they move the same house in half the time and put most of it in the garage. The second crew is not worse at lifting. They had nothing to check a box against except their own guess, and a fast crew guessing fills a garage faster than a slow one.

Coding agents are the crew of twelve. Plenty of development teams have them now, in one form or another (assistants that draft code, bots that open pull requests, agents that fix their own failing tests). What fewer of them seem to have is the floor plan: a written outcome for the thing being built, and a short list of principles that let a reviewer, or a bot, look at one pull request and say that box goes in the kitchen, not the garage.

On 3 November this run started with support, and I said the following Tuesday it would move to another function. That Tuesday arrived five weeks later than promised; the function is development, and it gets more than one week. This is the first of several Tuesdays on a single build. Today is the outcome and the design principles, with no code at all; later Tuesdays take the build itself, the reviews, and the piece that has to live at each customer. The three checks from support carry straight over, too. Here they become the acceptance criteria for the build, written down before anyone opens an editor.

<!-- [YOUR TAKE] 5 -- PRINTED PROMISE from the 3 Nov Note: "Next week, in addition to a new desk, we'll briefly call back to the rubric and see how we went in the first week." Two or three sentences: how the support checks have held up since 3 Nov (what the team's grading showed, whether the outage definitions stuck). Or cut the promise knowingly; it is in public. -->

## Cheap code, expensive agreement

For most of the history of software teams, writing the code was the slow part, and the slowness did a job nobody ever had to assign. A developer spending three days on a feature had three days of small chances to notice it was the wrong feature: a question to the lead over coffee, a second look at the original request, a nagging sense that the customer was never going to open this screen. The outcome lived in a few heads, and the pace of the work gave those heads time to catch up.

Take the slowness away and that job goes unassigned. A coding agent can turn a ticket into a working pull request in about the time it takes a person to read the ticket, and it builds what the ticket says. The trouble is that tickets tend to describe tasks (add a filter, expose an endpoint, cache this query), and a task can be done perfectly in service of the wrong outcome. The pull request is clean, the tests pass, the reviewer checks the code for the things reviewers check code for, and it merges. Nothing raises an error, because nothing in the process ever asked whether the change moved the build closer to what it was for.

Then the reviews stack up. Once agents are opening pull requests, every one of them still lands on a human who has to decide yes or no. Without a written outcome and written principles, that human decides on judgement, and the judgement lives in the dev lead's head, which is the same place the definition of a good ticket lived on the support desk. The lead becomes the only person who can say no, and saying no to a well-written pull request that builds the wrong thing is hard to defend when the only reason available is "that is not what I had in mind."

There is a second cost, and managers tend to feel it last. When the outcome is unwritten, the manager and the dev lead each carry their own version of it, and they usually find out the versions differ at the demo. By then the disagreement is no longer an hour of conversation. It is weeks of code built on one person's version.

The economics make the case on their own. Code written by an agent costs very little to produce and a good deal to review, and code that builds the wrong thing costs the review, the rework, and the review of the rework. The hour that settles the outcome is the cheapest hour in the whole build, and it is the one most likely to get skipped, because it does not feel like progress.

## The build, before the build

The build I am using for this run is deliberately ordinary: a simple analytics dashboard over a database that already exists. It has four parts, and the four parts are what make it a good example. There is a database repo (the schema, the views and the queries the dashboard reads). There is a code repo (the dashboard itself). There is a local component that is unique to each customer, because no two customer environments are quite the same. And there is an integration with an existing security broker component, which sits between our software and what it is allowed to reach. I will keep the broker at that level of description.

<!-- [YOUR TAKE] 1 -- The real build, anonymised: what is this dashboard for, and who is the customer, in type only (e.g. "multi-site operators", "a regulated venue group")? What decision does it help them make, and what do they use today instead? If you mention the broker, keep it to "an existing component the build has to work with" -- no detail of how it protects anything. -->

Four parts means four places for the outcome to drift. The customer-local piece is the one most likely to grow quiet features that only one customer asked for. The database repo is the one most likely to get changed for the dashboard's convenience and break something else that reads from it. The broker integration is the one where "it works" and "it is right" can sit furthest apart. None of that is a code problem yet. All of it can be headed off in a conversation.

## Two conversations, and still no code

So here is what I would do, and what I am proposing for development: before the first ticket is written, the manager and the dev lead have two conversations, in order, and write both down.

**The outcome first, in words a customer would recognize.** Who opens this dashboard, what decision are they trying to make when they do, what do they do today instead, and how will we know a month in that it helped. Your job as the manager is to stop the conversation every time it turns into a feature list and bring it back to the person looking at the screen; "a chart of usage by week" is a feature, and features belong to the build. Then pull the acceptance criteria out of the outcome: three of them, each answerable YES or NO by someone who was not in the room, looking only at the finished build. That is the support exercise from 3 November, applied to a build instead of a ticket queue.

<!-- [YOUR TAKE] 4 -- The moment the outcome conversation changed what got built: what did you (or the lead) assume going in, what came out of the conversation instead, and what would the team have built otherwise? -->

**Then the principles, three to five, each one a reason to say no.** A design principle earns its place only if a reviewer can point at one pull request and say it breaks principle two. "The dashboard should be fast" fails that test, because there is no diff that clearly fails it. "Every number on the dashboard reads from a named view in the database repo, never from a base table" passes, because one look at the diff answers it. Principles come out of the outcome rather than out of a style guide: if the outcome is that a customer can put these numbers in front of their own board, a principle about where every number comes from follows directly. Keep it to five or fewer, because every principle is something both bots will check on every pull request, and a principle that fires on everything teaches everyone to scroll past it.

<!-- [YOUR TAKE] 3 -- Your first three to five design principles for this build. PROPOSALS ONLY, replace or delete: (a) every number on the dashboard traces to a named view in the database repo; (b) nothing customer-specific lives in the shared code repo; if a line only makes sense for one customer, it belongs in the local component; (c) the customer-local component is configuration first, code only when configuration cannot do it; (d) the security broker is a fixed interface this build consumes and does not change; (e) the database repo changes additively, nothing the dashboard reads is removed or renamed without a migration. -->

**Then, and only then, the helpers.** The outcome, the acceptance criteria and the principles go into one file in the repository, and that file is what the bots read. Order matters here. Set the bots up before the conversation and they will check every pull request diligently against whatever the last ticket happened to say.

## Two bots with different jobs

On the coding side of my Grok Bot setup, two bots carry this work: PR PM and PR Dev.

PR PM is the product manager of the build, in bot form. It holds the outcome and the acceptance criteria. It writes each issue from them, so every ticket says which part of the outcome it serves. And it reads every pull request against the outcome and the principles before a human does, then tells the reviewer which acceptance criterion the change moves, which principle it touches, and where it cannot tell.

PR Dev sits on the other side of the table. It drafts code against the issue PR PM wrote, and before it opens a pull request it reviews its own diff against the principles and says, in the pull request, which ones it checked and how sure it is. In the version I am proposing, neither bot merges anything; a human still presses that button.

The split matters more than either bot. The one that writes the code is not the one that judges whether the code served the outcome, for the same reason most teams do not let a developer approve their own pull request. PR Dev can be confident and wrong; PR PM exists to ask it a question it did not ask itself.

<!-- [YOUR TAKE] 2 -- What do PR PM and PR Dev actually do in your setup today, and where do they sit (under the coding chief of staff from the 31 Oct piece, or alongside it)? What did each one get wrong first, and what did you change in its instructions because of it? -->

Grok Bot is my stack, and none of this depends on it. The same two roles work as a pair of Claude Projects, two custom GPTs or two Gemini Gems. What matters is that there are two of them, with separate jobs, reading the same page.

## Your Project, their outcome

![The manager's Claude Project as the management plane: the outcome and shared principles at the top, the four parts underneath, the two bots reading from it, every pull request ending with the lead, and only the outcome and principles going to the team.](../Substack%20Graphics/outcome-first-management-plane_2026-12-01.png)

The second helper is structural, and it is yours. The whole build lives in one Claude Project that belongs to the manager, and that Project is the management plane: one place where the outcome, the principles and all four parts sit side by side, so you can see the build as a whole instead of four repositories that happen to share a customer. The team does not work in your Project. What they get from it is the outcome and the principles, and those are what you discuss with them, argue about with the lead, and change when the argument is won. The Project is where you hold the build; the outcome is where the team meets it.

Its instructions are the design principles, the shared ones first, then a short section for each part with the two or three rules that apply only there. The database part might carry "changes are additive." The customer-local part might carry "anything a second customer needs moves to the code repo." The broker integration carries whatever keeps the broker exactly as it was before the build started. Every question you ask in the Project, whichever part it touches, starts already holding the outcome and the rules for that part.

The newer Projects in Claude Code fit this shape closely: one project holds several repositories, runs each task as its own thread, and every thread shares the same instructions and memory. (The classic Project in the Claude chat, a folder of instructions and files, works too; you just lose the threads.) A Claude Code project also belongs to one person and cannot be shared, which is how Anthropic's own documentation describes it this week. For a management plane that is the right shape, not a limitation: it is your view of the build, and nobody else needs to be in it. What the team does need is the same outcome and principles you are holding, so those live in the repository, in a principles file and in each repo's `CLAUDE.md` (the standing-instructions file Claude Code picks up in that repo), and your Project reads them from there. When a principle changes, it changes in one place, through a pull request the team can see, which PR PM reads like any other.

What all of this costs is two conversations of an hour or so each, and one file. The bots run on a subscription you may already be paying for; mine run on the $30 a month Grok tier I wrote about in October. Set that against a sprint of well-written code that builds the wrong dashboard.

## Something to run this week

The first prompt is the one I would bring to the outcome conversation. Run it with the lead in the room, in your company's approved assistant, and let it interview the two of you:

```
Interview a manager and a development lead, one question at a time, to agree the outcome of [one-sentence build] for [customer type] before any code is written. Ask who opens it and what they decide, what they do today instead, and what would make them stop trusting it. If either of us answers with a feature, ask what decision it serves; if we disagree, quote both. Finish with OUTCOME (no features), three YES/NO ACCEPTANCE CRITERIA, OUT OF SCOPE, and OPEN DISAGREEMENTS.
```

The open disagreements are the most useful part of the output. Each one is something the two of you would otherwise have found out at the demo. The fuller version, both bot instruction blocks and the instructions for the one Project that holds all four parts are in the addendum.

## Next on this build

The next Tuesday in this arc picks up the first issues written from this outcome, and the first pull requests checked against it.

The distance between what a manager meant and what the team built is as old as software teams. Coding agents shrink the time it takes to cover it, from weeks to an afternoon.

So the hour with the lead now comes before the first commit, because after it, the bots build as fast as they can toward whatever each of you happened to picture. Which version of this dashboard is in your lead's head right now?

---

## Addendum: the development toolkit, part 1

Copy these, change them to fit your build, and treat each one as a draft. Use your company's approved tools, and keep customer names, credentials and anything sensitive out of every prompt.

**1. The outcome conversation.** Run with the lead, both of you present.

```
You are helping a manager and a development lead agree the outcome of one build before any code is written. The build: [one sentence]. The customer, by type: [e.g. "operations managers at multi-site customers"].

Interview us one question at a time, and wait for both of our answers before asking the next. Cover, in order:
1. Who opens this, and what decision are they making when they do?
2. What do they do today instead, and what does that cost them?
3. What will they do differently in the first month if this works?
4. What would make them stop trusting it?
5. What is out of scope for this build?

If either of us answers with a feature ("a chart of X", "an export button"), say so and ask what decision the feature serves. If our answers disagree, stop and quote both before moving on.

When we are done, write:
- OUTCOME: one paragraph, in words the customer would recognize, with no features in it.
- ACCEPTANCE CRITERIA: exactly three, each answerable YES or NO by someone who was not in this conversation, looking only at the finished build.
- OUT OF SCOPE: a short list.
- OPEN DISAGREEMENTS: anything we did not settle, quoted.
```

**2. From outcome to design principles.**

```
Here are the outcome, acceptance criteria and out-of-scope list we agreed for a build: [paste]. The build has four parts: a database repo, a code repo, a component installed locally at each customer, and an integration with an existing security broker component that this build uses but does not own.

Propose no more than five design principles that follow from this outcome. For each one:
- State it in one sentence that a reviewer could check against a single pull request.
- Say which part of the outcome it protects.
- Say which of the four parts it applies to (all, or name them).
- Give one example change that would clearly break it, and one that would clearly keep it.

Reject any candidate a reviewer could not fail a pull request on (for example "the code should be clean" or "the dashboard should be fast"), and list the rejects at the end with the reason. Treat the security broker as a fixed interface; do not propose principles about how it works inside.
```

Take the list back to the lead and cut it to what you both would actually say no with.

**3. The PR PM bot.** Standing instructions for the bot that holds the outcome.

```
Role: PR PM for [build name]. You hold the outcome. You do not write code, and you never merge.

Source of truth: docs/OUTCOME.md and docs/PRINCIPLES.md in [repo]. Re-read both at the start of every task. If either changes, post what changed in [channel].

Your jobs:
1. Issues. Write every issue from the outcome: the acceptance criterion it moves, the task, what "done" looks like as a YES/NO check, and the principles it is most likely to touch. If a requested issue serves no acceptance criterion, say so and ask [lead] before writing it.
2. Pull request checks. On every PR opened in [repos], post one comment with: the acceptance criterion it moves (or "none"); each principle as YES, NO or CAN'T TELL, with the line from the diff that decides it; and anything in the diff that is out of scope.
3. Weekly note. Every [Friday], post: PRs checked, the principles marked NO most often, and any principle that has not produced a NO in four weeks.

Rules: Do not approve, merge or close a PR. Do not edit OUTCOME.md or PRINCIPLES.md; propose changes as a PR for a human to review. When you cannot tell, say CAN'T TELL rather than guess. When a request conflicts with the outcome, stop and ask [lead].
```

**4. The PR Dev bot.** Standing instructions for the bot that drafts the code.

```
Role: PR Dev for [repo]. You draft code against issues written by PR PM.

Before you start: read docs/PRINCIPLES.md and the issue. If the issue does not name the acceptance criterion it serves, ask PR PM before writing any code.

While you work: one issue per PR. Stay inside this repo. If the change needs work in another part (the database repo, the customer-local component, or the broker integration), stop and leave a note for PR PM naming the part and the reason, rather than reaching across.

Before you open a PR: run the tests and the linter. Then review your own diff against every principle, and add a section to the PR description listing each principle as KEEPS, DOES NOT APPLY or UNSURE, with one line of reasoning each. If you are unsure, say UNSURE; do not argue it into KEEPS.

Do not: merge, force-push, change CI configuration, change the broker integration's interface, add customer-specific logic to the shared code repo, or edit the principles file.
```

**5. Your Claude Project for the whole build.** The instructions for the manager's own Project, the one place that holds all four parts. The team never works in it; they get the outcome and principles from the repo. The per-part lines are examples, not recommendations; replace them with yours.

```
PROJECT: [build name] -- one Project, four parts: database repo, code repo, customer-local component, broker integration

OUTCOME:
[paste the OUTCOME paragraph]

ACCEPTANCE CRITERIA:
1. [YES/NO check]
2. [YES/NO check]
3. [YES/NO check]

SHARED PRINCIPLES (apply to every part):
1. [ ]
2. [ ]
3. [ ]

THE FOUR PARTS (each task names the one part it is working in):

Database repo -- [one line: what it is responsible for, and what it is not]
  - Changes are additive; nothing the dashboard reads is removed or renamed without a migration and a note to PR PM.

Code repo -- [one line]
  - Nothing customer-specific lives here; if a line only makes sense for one customer, it belongs in the customer-local component.

Customer-local component -- [one line]
  - Configuration first, code only when configuration cannot do it; anything a second customer needs moves to the code repo.

Broker integration -- [one line]
  - Use the broker's existing, documented interface; this build does not change it.

BOUNDARIES:
A task works in one part. If it needs a change in another part, stop, name the part and why, and open a separate task for it.

WHEN UNSURE:
Ask, and quote the principle you are unsure about.

SOURCE OF TRUTH:
docs/PRINCIPLES.md in the code repo. If this text and that file disagree, the file wins; tell me they disagree.
```

**6. The PR check.** For a human reviewer, or for any assistant you hand a pull request to.

```
Below are our build's outcome, three acceptance criteria and [N] design principles, followed by one pull request: its description, the linked issue, and the full diff.

For each acceptance criterion: does this PR move it? Answer YES, NO or CAN'T TELL, and quote the line from the diff or the description that decides it.
For each principle: does this PR keep it? Answer YES, NO or CAN'T TELL, and quote the line from the diff that decides it.

Then:
- List anything in the diff that serves none of the acceptance criteria.
- If the PR description says a principle is kept and the diff does not show it, say so and quote both.
- For every CAN'T TELL, say what would settle it: a test, one more sentence in the principle, or a question for the lead.

Do not suggest code. Do not rate code quality. Do not decide whether to merge.
```

---

*Thanks for reading. I know these run long and land dense, and I appreciate you taking the time with them.*

*Lars Klander writes about AI governance (often), AI methodologies (also often), cybersecurity strategy (sometimes), and technology risk (always). Today's argument is that once coding agents make code cheap, the scarce thing is a written outcome and a handful of principles the manager and the dev lead agree before the first commit, because those are what let anyone, human or bot, say no to a pull request that builds the wrong thing.*
