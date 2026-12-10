+++
title = 'Build the Machine Before You Buy the Tool'
date = 2026-12-10T09:00:00Z
draft = true
+++

A tool can make work visible without making the work coherent.

I see this whenever a recurring problem produces another dashboard, tracker, alert, or report. Each addition feels like progress because it gives us something new to inspect. Then the same question returns: who is this for, what decision should it produce, and what happens after the decision?

In *Technology Strategy Patterns*, Eben Hewitt describes a business machine as a connected system of customers, outcomes, activities, deliverables, processes, tools, roles, and metrics. The useful part is not the model's vocabulary. It is the order.

**Define the purpose and work before you define the machinery.**

## A dashboard is not a process

Imagine a household trying to control its spending. Someone builds a spreadsheet with every purchase, category, and monthly total. The spreadsheet is accurate, colourful, and automatically updated. The household still overspends.

The problem is not a lack of data. The missing machine is the set of agreements around the data:

- Who decides how much can be spent?
- Which outcomes matter for this month?
- Who reviews the numbers?
- What action follows an exception?
- How do we know the action changed the outcome?

Without those answers, the spreadsheet is an observation point. It records behaviour. It does not manage it.

The same pattern appears in technical work. A new control may expose a growing list of issues, but visibility only becomes improvement when someone owns the review, the remedy has a route, and the result can be measured.

## Map the machine in the right order

When I find myself working through recurring operational work, I try to map the system in seven steps.

1. **Customer:** name who receives the outcome, even when that customer is another internal team.
2. **Outcome:** describe the condition that should change.
3. **Activities:** identify the repeated work needed to create that change.
4. **Deliverables:** define what each activity produces.
5. **Process:** show how the deliverables move from one activity to the next.
6. **Roles and tools:** assign ownership and choose technology that supports the flow.
7. **Metrics:** measure whether the outcome improved, not whether the dashboard stayed busy.

The sequence matters. Starting with a tool makes the tool look like the system. Starting with an outcome makes the tool prove whether the system works.

## Find the hotspots, not the loudest symptoms

A map also shows where attention is useful. Hewitt calls for finding hotspots as the machine is made visible. I think of a hotspot as the place where useful work stops, waits, repeats, or becomes unclear.

That is different from the place with the most alerts. An inbox can be loud because everything is visible. A handoff can be dangerous because nothing is visible. A report can grow each week because producing it is easy while acting on it is not.

**Optimise the flow of decisions, not the volume of signals.**

A useful question at each hotspot is: what is the smallest change that keeps the outcome moving? Sometimes it is a clearer owner. Sometimes it is a decision rule. Sometimes it is removing an approval. Only after that do I ask whether a tool should automate the step.

## Tools come last

Putting tools last can feel backwards when there is pressure to show progress. A purchase is tangible. A configuration screen can be demonstrated. A shared definition of the customer and outcome is less theatrical.

But shared definitions are what survive when the tool changes.

I now treat a new platform, dashboard, or automation as a component of a machine, not the machine itself. Before adding it, I want a sentence for each of these:

- This work exists to improve this outcome.
- This role owns this decision.
- This input becomes this deliverable.
- This measure tells us whether the outcome changed.

If those sentences remain vague, the tool will inherit the vagueness and make it easier to operate at scale.

## Remember

A tool can accelerate a system, but it cannot supply the system's purpose. **Map the outcome and the flow of work first. Then choose the tool that makes that machine easier to run.**
