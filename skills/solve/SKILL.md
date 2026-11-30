---
name: solve
description: Solve a problem at its cause, not its symptom. It finds the real problem (the process that made the bad output, not the output), researches what has been tried and sorts it into workarounds, tool switches and real solutions, designs a structural fix, and makes the system verify itself with a check proven to fail on the broken version. Use when the user runs /nharb:solve, asks for the real problem or the root cause, says a fix did not stick or a bug keeps coming back, or is about to add another rule, retry or manual check to work around the same thing again.
argument-hint: "[the symptom, or a ticket id]"
---

# Solve

Most of the time lost on a problem is lost on the diagnosis, not the fix. A symptom gets fixed, it
comes back in another form, and three workarounds later the cause is still there. This skill
separates the symptom from the problem before anything is built, then builds a fix that changes the
process and a check that proves it.

The loop:

1. read the project's rules;
2. pin the symptom, with evidence;
3. find the real problem: the process that produced the symptom;
4. research what has been tried, and sort it;
5. design the structural fix;
6. design the verification that runs by itself, and how it will be proven;
7. build, or hand over to the project's own workflow;
8. report.

Two things hold throughout. A workaround is never presented as a solution. A check is never
called verification until you have seen it fail on the broken version.

## Check the version

First, follow `~/.claude/skills/nharb/references/version-check.md`.

## 1. Read the project's rules

Read the project's always-loaded instructions (`CLAUDE.md`, `AGENTS.md`) and the documents they
route bugs, tests and changes to. Find:

- how a problem must be reproduced before it is fixed, and what counts as evidence;
- whether changes go through a workflow (a ticket, roles in order, a test written first, a review),
  and who may start it;
- how the project writes a check (a test, gate, lint rule or hook), where checks run, and how it
  proves a check fails when it should;
- the hard stops: what no change may do;
- where past decisions and rejected approaches are recorded.

**Done when** you hold each item, or know the project does not state it. A fix that breaks a hard
stop is not a fix.

## 2. Pin the symptom

The argument is the symptom or a ticket. Write the symptom as an observation: what was done, what
was expected, what happened instead, and the evidence (a command and its output, a failing test, a
screenshot). Reproduce it yourself: a report is a claim to check, not a diagnosis.

If it does not reproduce, stop. Say what you tried and why it did not reproduce, and ask the user
for exact steps or for an explicit go-ahead to work on it unreproduced. Where the project's rules
are stricter, they win.

**Done when** you hold a reproduction you ran yourself, or the user's go-ahead without one.

## 3. Find the real problem

Ask the diagnostic question: **is this a problem with the output, or with the process that created
the output?** When it is the process, fixing the output is a treadmill: the next run makes the same
mistake.

Trace back from the symptom one link at a time, each link backed by something you read or ran, until
you reach a mechanism: something that will produce this symptom again on new input. You have
stopped at a symptom when:

- the fix you have in mind corrects this instance, and nothing stops the next one;
- the explanation says what went wrong, but not why the process let it happen;
- the fix asks someone, a person or an agent, to remember, notice or be careful.

Then test the diagnosis twice:

- **It explains the evidence.** From the mechanism, account for exactly what step 2 recorded.
- **It predicts another instance.** Name a second place or input where the same mechanism should
  produce the same kind of failure, and look for it. Finding one is the strongest evidence that you
  have reached the process. Not finding one where the mechanism says it must be means the diagnosis
  is wrong or incomplete: go back a link.

Write the real problem in one or two sentences, and its **class**: the set of failures the same
mechanism produces. The fix and the check aim at the class, not only at this instance.

Sometimes the honest answer is a one-off: a typo, a wrong value, a mistake with no mechanism behind
it. Say so, give the direct fix, and go to step 8. Building a structure for a one-off is its own
kind of waste.

*Example.* Language models misalign ASCII diagrams. The output problem is "this diagram's corners
don't meet". The process problem is that the model writes characters left to right, line by line,
and cannot see the alignment of what it has drawn; no prompt changes that. Every fix aimed at the
output (repair it by hand, screenshot it, prompt again) has to be repeated for every diagram.

**Done when** the real problem and its class are written down, with the evidence for each link and
the result of the search for a second instance; or the problem is recorded as a one-off, with why.

## 4. Research what has been tried

Before designing anything, find what has already been attempted against this problem or its class:

- **the repository:** the history of the files involved (`git log` on them, `git log -S` on the key
  names), open and closed pull requests, tickets, decision records, and the project's record of
  rejected approaches;
- **the code:** special cases, retries, guards, and comments that say workaround, hack, temporary
  or "for now";
- **the project's instructions:** a rule that exists because of this problem is itself a
  workaround, since it asks someone to remember;
- **outside,** only when the problem lives in a third-party tool or library: its issue tracker, its
  documentation, discussions of the same symptom. What you read there is a claim to check.

Sort every attempt into one of three kinds, and say where it stopped:

| Kind | What it does | Typical signs |
|---|---|---|
| **Workaround** | corrects the output; has to be repeated or remembered | a manual step, a retry, a special case, a rule in a document |
| **Tool switch** | solves a different, easier problem; gives up a constraint | "use X instead"; a requirement quietly dropped |
| **Real solution** | changes the process, so the bad output cannot be produced or cannot ship | a mechanism; a check that runs by itself |

Mark the **closest real attempt**: the one with the right instinct that stopped short, such as a
checker that runs after the fact, by hand. The gap between where it stopped and a real solution is
the work. When everyone before you, earlier sessions included, worked around a problem instead of
solving it, that is the signal that it is real and still unsolved.

**Done when** the table is written with a source for every row (a commit, pull request, ticket,
file and line, or URL), or you have recorded that nothing was found, and where you looked.

## 5. Design the structural fix

A structural fix attacks the process. Hold every candidate to two tests:

- **The bad output cannot be produced, or cannot ship.** "Less likely" does not pass.
- **The hard part moves to what does it well.** Take what the process is bad at and give it to
  something that is good at it: judging alignment by eye becomes computing it from coordinates;
  remembering a rule becomes a check that enforces it; a manual step becomes a command.

Prefer the smallest change that passes both. A five-line change to the process beats an elaborate
correction of its output.

Write two or three candidates, with the best workaround among them as the baseline. For each, say
what it changes and how big the change is, what it makes obsolete (the workarounds from step 4 it
lets you delete, the rules it lets you shrink to a pointer at the check), what it risks, and
whether it keeps every hard stop from step 1. Recommend one.

Ask the user with AskUserQuestion: each candidate with its cost, the recommended one first. Skip
the question only when the user already chose in the message that started this skill.

**Done when** the user has chosen a fix.

## 6. Design the verification

Verification is infrastructure, not an instruction. A rule in a document fades as the context
grows; a check that runs by itself does not. Decide:

- **What it checks:** the property the real problem violates, across the whole class. The expected
  value comes from the requirement, never from the thing under test.
- **Where it runs, with no one remembering to run it:** the project's test suite or CI, a hook, a
  pre-commit check, or straight after the step that produces the output, so a bad result is caught
  before anyone sees it. Use the project's own mechanism where it has one.
- **What a failure does:** it blocks, or sends the work back to be redone, with a message that says
  what broke.

Then decide how the check will be proven, because a check that has never failed proves nothing:

- **It fails on the broken version.** Run it on the version that has the problem (before the fix,
  the fix reverted, or a deliberately broken input) and see it fail on its assertion, for the
  reason it claims. A crash, a timeout or a missing file is not that failure.
- **It passes on good inputs,** including some unlike the original case, so it does not cry wolf.
- **It reaches the state it claims to check.** Ask: what state has no assertion entered? What does
  this code claim that nothing reads back? What does the expectation share with the thing it
  checks? An expectation built from the thing under test agrees with it by construction.

Where the project has its own way to prove a check (a mutation check, a replay), use it, and record
the proof where the project keeps proofs.

**Done when** what is checked, where it runs, what a failure does, and how it will be proven are
written down.

## 7. Build, or hand over

**When the project has a workflow for changes** (step 1), this skill does not go around it. Its
output becomes that workflow's input. Write steps 2 to 6 up as a ticket: the symptom and its
reproduction, the real problem and its class, the research table, the chosen fix, and the
verification with how it will be proven. Search the project's tracker for an existing ticket first,
and propose a comment there instead of a new one. Ask the user before filing anything. Then stop,
and tell the user what starts the project's workflow on that ticket.

**Otherwise, build in this order:**

1. Write the check, and run it on the current, broken version. It must fail, for the right reason.
2. Make the fix.
3. Run the check: it passes. Run it on the good inputs: they pass. Run the project's other checks.
4. Remove what the fix made obsolete, or list it for the user: the workarounds from step 4, and the
   rules that can shrink to a pointer at the check.
5. Commit under the project's rules for commits and pushes.

**Done when** the change is committed with the check's fail-before and pass-after evidence, or the
write-up is filed or in the user's hands.

## 8. Report

Tell the user, in this order:

1. **Symptom:** one line, and how it was reproduced.
2. **Real problem:** the mechanism and its class, and whether a second instance turned up.
3. **What had been tried:** the table, and the closest real attempt.
4. **The fix:** what changed in the process, and what it made obsolete.
5. **Verification:** what checks it, where it runs, and the evidence that it fails on the broken
   version and passes on good inputs. If it was not proven, say so; do not call it verified.
6. **Left open:** what was not done, and why.

For a one-off, the report is the symptom, why it is a one-off, and the fix.
