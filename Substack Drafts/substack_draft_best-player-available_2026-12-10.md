<!--
Status: Draft v1 -- 1 Dec 2026. Not panelled. Not scheduled. Drafted ahead for his plane pass (Sun 6 Dec).
Slot: Thursday, the one argument (charter §1.2). Full six-seat panel after his pass.
Run: "Before the disciplines", part 1 of 2 (Thu 10 vision + AI board; Thu 17 alignment + people design).
Date: Thu 10 Dec 2026
Register: formal -- zero drafter contractions.

DELIBERATELY AVOIDED
- Tue 8 (Outcome Comes First): movers / crew / floor plan / garage; PR PM and PR Dev; the outcome-hour mechanics. Tuesday is named once as a series reference ("one floor up"), not re-argued.
- 3 Nov: head chef / pass / tasting; "three checks" (not used at all).
- 31 Oct Duet: band / singer / duet images.
- Sat 12 (Roast Room): the contrarian-seat PROMPT is not given here; Thursday argues for the seat, Saturday builds the personal one. Forward reference only.
- "blast radius"; any how-we-defend detail.
- Grepped Sep-Nov published for "best player available", "draft pick", "board of directors", "roast room": no hits.

SOURCES (primary, read 1 Dec 2026)
- Anthropic, "How AI agents shape experts' judgment calls", Herdagdelen, Joren, Tamkin, published 27 Oct 2026, https://www.anthropic.com/research/agents-judgment-calls
  - 61 recruited, 11 chose not to use the agent, 50 analysed; causal-inference professionals; Claude Code, Claude Opus 4.8; fictional farming co-op.
  - Four analytical decisions; lean set by coin flip; agent told to argue honestly, change its mind if evidence demanded, never mislead.
  - 86% followed the lean across the four (50% expected). Switched away from own stated preference 60% when agent disagreed vs 6% when it agreed (38 cases; 95% CI on the gap 24-82 points).
  - 77% repeated the agent's argument in at least one answer; 15% credited the agent.
  - Limitation (in text): lean deliberately strengthened; one task, one field, one model.
  - Quote used: "Organizations will need to decide deliberately which decisions need a person's own informed judgment".
  - Quote used: agents "rarely made a strong case for why an expert might prefer the other option".
- Commercial interest named in text: the model maker studying its own model.
- NFL / AFL draft: general knowledge, no figures, no named team or player.

OPEN [YOUR TAKE]
1. A rollout he watched go department-first (his company or one he advised), anonymised.
2. His one-line vision test (or the vision his shop actually tests tools against).
3. What "AI board of directors" means in his shop: who sits on it, how often, what it has decided.
4. (Optional, light) His team and a draft he still complains about -- a personal aside for the opener; delete if not wanted.
-->

# Best Player Available

*Before AI goes department by department, a company needs two things in place: a vision a team can test a tool decision against, and a small standing board, with at least one seat that argues back, that decides what gets handed to a machine and under whose name.*

Most companies are rolling out AI one department at a time. Far fewer have said what the whole thing is for.

For my Australian readers, the NFL draft is the night each spring when American football teams take turns choosing college players, much like the AFL national draft with more television and louder suits. Every front office walks in with the same argument still running. One school says take the best player available: whoever is highest on your board when your pick comes up, whatever position he plays. The other school says draft for the scheme: decide what kind of team you are trying to be, then take the player who fits it. Both schools produce winners. What reliably produces a losing team is a third approach, where nobody has decided what kind of team it is, and each position coach lobbies for the best player available at his own position. Every coach gets a good player. The team ends up with three excellent quarterbacks and nobody to block for any of them.

**[YOUR TAKE] 4 (optional)** Your team, and one draft you still complain about. One or two sentences, as a personal aside here. Delete this if you would rather keep the opener tight.

That third approach is roughly where a lot of AI rollouts are right now. Development picks the best coding agent it can find. Support picks the best triage bot. Finance picks the best invoice reader, marketing picks the best content tool, HR picks the best screening assistant. Each pick is defensible on its own, and each department head can show you the numbers. What no department head can show you is whether the company is any better at the thing it exists to do, because that was never written down before the picks started.

This piece is the first of two Thursdays stepping back from the department-by-department run I have been doing on Tuesdays. Before we go much deeper into any single discipline, I think there are two things that have to come first, and this week is about both of them: a vision, and a board.

## Six good picks and no team

Start with what the department-by-department rollout costs, because the costs show up slowly and in other people's budgets.

The obvious one is licences. Six departments buying six tools will often buy three of them twice, because a general-purpose assistant bought by marketing does most of what the general-purpose assistant bought by finance does. That waste is real and it is also the smallest cost on the list, because it is visible. Somebody in procurement will eventually find it.

The less visible cost is data. Each of those tools needs something to read, so each department negotiates its own access: which systems the tool can see, which customer records, which documents. Six negotiations, run by six people with six different instincts about what is sensitive, produce six different answers to the same question. When the regulator, the auditor or a customer's own security team asks where customer data goes when it touches AI, the honest answer is a spreadsheet that has not been assembled yet.

The cost I think matters most, and the one that is hardest to see from inside any one department, is that each department also decides, on its own, what a machine is allowed to do without a person. Support lets the bot issue a refund under fifty dollars without anyone looking. Finance requires a human to approve any credit to a customer account, at any amount. Those are the same money, leaving the same company, under two different rules, and neither department is wrong about its own room. Multiply that by every kind of action a tool can take (send, approve, publish, delete, pay, sign) and the company now has a delegation policy, it just has six of them, and none of them was written by someone looking at the whole.

**[YOUR TAKE] 1** A rollout you watched go department-first, at your company or one you advised, anonymised. What did each department pick, and when did someone notice the picks did not add up to anything? What did it cost to untangle?

None of this is an argument against moving fast in a department. It is an argument that the departments need something to check their picks against, and right now, in most of the conversations I have with other executives, they do not have it.

## A vision you can hold a tool up against

The word "vision" has been worn smooth by a few decades of laminated posters in the break room, so it is worth being specific about what kind of vision this is.

A vision for AI earns its place only if a team lead can hold one tool decision up against it and get a yes or a no. That is the whole test. "We use AI to become the most innovative company in our sector" fails it, because there is no tool decision it could ever rule out; every purchase is innovative to the person making it. "We use AI so that every customer gets a correct answer from someone who knows their account, faster than they do today" passes it, because you can hold a chatbot that answers customers on its own up against that sentence and see that it does not fit, while a tool that drafts an answer for the person who knows the account fits exactly.

On Tuesday I did a version of this for a single build: agree what the build is for before anyone opens an editor. This is the same move, one floor up, and it is harder at this height for a simple reason. A build has a dev lead who carries the definition of right in their head. In most companies, no one holds the job of carrying the definition of right for every department's use of AI, which is precisely why it so rarely gets written.

A good vision of this kind is short, and it is usually uncomfortable, because it rules things out. The sentence above rules out an entire category of customer-facing automation that a support department could make a decent business case for. That is the point of it. A vision that rules nothing out has not done any work, and a vision that rules out something a department wanted is the first sign it is doing its job.

**[YOUR TAKE] 2** Your one-line vision test, or the sentence your shop actually holds tool decisions up against. If it ruled something out that a team wanted, what was it?

Two lines are usually enough. One says what the company uses AI for, in terms a customer would recognize. The other says what the company will not hand to a machine, at any price. The second line tends to be the more useful of the two, because it is the one people argue about, and the argument is where the vision gets real.

## A board that argues back

The vision tells a department what to check its picks against. Something still has to make the calls the vision does not settle, and those calls keep coming: a new tool every month, a new capability in an existing one, a department asking whether the bot can now send without a person looking. That is the job of the second thing, which I have taken to calling an AI board.

The case for building disagreement into that board comes from a study Anthropic published at the end of October. Anthropic makes Claude, so this is the model maker studying its own model's pull on the people who use it, which is worth keeping in mind in both directions: it is a vendor finding, and it is not a flattering one. The researchers gave 50 professional data analysts, all experienced in causal inference (working out from data whether one thing actually causes another), a realistic analysis to run with Claude Code. Along the way each analyst faced four judgment calls with two defensible answers. Before each session, a coin flip secretly decided which answer the analyst's agent would lean toward, and the agent was told to argue honestly for its lean, to change its mind if the evidence demanded it, and never to mislead.

The analysts went with the agent's lean 86% of the time, where you would expect about half if the agent made no difference. Where an analyst had already said which way they leaned before the agent weighed in, they switched away from their own view 60% of the time when the agent disagreed, and 6% of the time when it agreed. That last comparison rests on only 38 cases, and the researchers say plainly that the estimate is imprecise. Afterwards, 77% of the analysts explained their choices using the agent's arguments, sometimes word for word, and 15% credited the agent anywhere.

Two honest caveats, both from the paper itself. The researchers deliberately strengthened the agent's lean in order to measure it, so in everyday use the effect may be smaller. And it is one task, in one field, with one model. Even so, two lines in their conclusions are the reason this is a Thursday piece and not a footnote. The agents, they found, "rarely made a strong case for why an expert might prefer the other option." And: "Organizations will need to decide deliberately which decisions need a person's own informed judgment."

That second sentence is the job description for the board, and the first one tells you who has to be sitting on it.

**Small, standing, and with a seat that argues back.** Four or five people, meeting on a fixed cadence, not convened when something goes wrong. Someone who owns the money. Someone who owns the customer. Someone who owns the risk. Someone from the floor who will actually live with the tool on a Tuesday afternoon. And one AI seat whose standing instruction is to make the strongest case for whichever option the room is leaning away from. The study shows what happens when only one side gets argued well; the seat exists so that the board is never in that position by accident.

**Three questions, and only three.** The board decides what gets delegated, to what, and under whose name. What gets delegated: the task, at what reach (read only, draft for a person, act on its own, act on its own below a threshold). To what: which tool or agent, with access to which systems. Under whose name: which person signs for the result when the machine gets it wrong, because something will, and a decision with no name on it is a decision nobody is checking. Budgets, vendor selection and roadmaps belong to the departments, inside the vision. The board is not a steering committee with a new letterhead.

**One register, kept on a single page.** Every decision the board makes goes on one list: the task, what it was delegated to, the reach, the name, and the date it gets looked at again. That page is the answer to the auditor's question and the customer's question, and it is the thing that turns six delegation policies back into one. It is also the first place a new department head should look before they pick anything.

**[YOUR TAKE] 3** What "AI board of directors" means in your shop. Who sits on it, how often it meets, whether there is an AI seat and what it is told to do, and one call it made that a single department would have made differently.

## What it costs, against what it saves

The board costs an hour of four or five senior people every two weeks, plus whatever subscription the AI seat runs on, which is almost certainly one the company already pays for. The vision costs an afternoon to write and several uncomfortable weeks to agree, because the second line will rule out something somebody wanted.

Set that against the alternative. Six departments each re-deciding the same delegation questions, slightly differently, with no one comparing the answers. A data map that exists only as the sum of six private negotiations. And, if the study is even partly right about how people work beside these tools, sign-offs across the company that look like independent judgment and are not. In my experience, the expensive surprise in technology programmes is rarely the tool that failed. It is the two tools that each worked perfectly and turned out to have been told different things.

## Next Thursday, the people

Next Thursday is the other half of this: alignment, meaning how the vision and the board's register actually reach the people doing the work, and people design, meaning what the jobs look like once a share of each one has been delegated. On Saturday, I will build the personal version of the argue-back seat, the one you can set up for your own decisions in an evening, prompts included.

The draft is going to happen whether or not anyone decides what kind of team this is. Every department is already on the clock, and every one of them will make a defensible pick.

The question for a company is not which tool is best. It is what the company is for, and who gets to hand which part of it to a machine. If nobody has written that down yet, the departments are drafting for you.

---

*Thanks for reading. I know these run long and land dense, and I appreciate you taking the time with them.*

*Lars Klander writes about AI governance (often), AI methodologies (also often), cybersecurity strategy (sometimes), and technology risk (always). Today's argument is that a company rolling AI out department by department needs two things first: a vision short enough to rule a tool decision in or out, and a small standing board, with one seat that argues the other side, that decides what gets delegated, to what, and under whose name.*
