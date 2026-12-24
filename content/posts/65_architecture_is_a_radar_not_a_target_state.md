+++
title = 'An Architecture Is a Radar, Not a Target State'
date = 2026-12-24T09:00:00Z
draft = true
+++

I have sat in reviews where someone opens a diagram titled "target state". It is neat, it is layered, and it describes the system we intend to be running in two years. Everyone nods and the meeting ends. A year later the diagram appears again, unchanged, while the system underneath it has moved somewhere else.

Eben Hewitt's *Technology Strategy Patterns* offers a different shape for the same job. He describes the Technology Radar, a pattern ThoughtWorks made popular: a set of concentric rings divided into four areas, each item placed by how much confidence it deserves right now. **The point is not to draw the destination. The point is to show how your thinking stands today, and to keep it current.**

## A photograph of a plan

A target state is a photograph. It captures an intention on the day it was approved, then quietly ages. Nobody owns it, because owning a picture of the future feels like someone else's job. When the ground shifts, the photograph does not notice.

I keep running into the same shape outside architecture. A document gets written to describe how a process works or should work, gets approved, and then the world moves while the document stays. The fix is never a better first draft. The fix is a habit of review with a date and a name attached.

A radar is built for that habit. It is an instrument, not a portrait.

## The rings are decisions, not categories

The four rings are the useful part:

- **Adopt:** standard for new work. Build here without asking.
- **Trial:** worth using on a real project, with a clear way back.
- **Assess:** worth reading, a spike, a conversation. No commitment yet.
- **Hold:** do not start new work on it. Contain what already exists.

Each ring answers a question a team would otherwise bring to a meeting. Read the radar and you already know what to do next Monday. **A ring that contains a verb saves more time than a box that contains a logo.**

I like Hold most. It is the ring that prevents the same argument every quarter. Saying "we are holding this" is not a verdict on the person who chose it years ago. It is a boundary about new work, written down in public.

## Make it something people can argue with

A radar that never moves is a target state drawn in circles. The value lives in the loop around it: publish it, invite suggestions, review it on a calendar, and record why an item moved from one ring to another.

The invitation matters as much as the diagram. Teams see tools and practices you have not heard of. A radar gives them a place to put that, and gives you a signal about what is getting attention at the edge of the work. **The review is where the radar earns its keep, not the poster.**

The tool behind the pattern lets you choose your own areas, so the same idea works beyond tools and platforms. I could see areas for practices, for vendors, or for the parts of a delivery process that keep changing.

## What I am changing

I do not have a radar poster on the wall, and I am not sure I need one yet. What I am taking is the discipline behind it:

- Describe the current view, not a frozen future.
- Give every item a verb, so a reader knows what to do with it.
- Keep a Hold list, and treat it as protection rather than criticism.
- Put a date and an owner on the next review before publishing.

That last line is the whole difference between a radar and a diagram. One has a next review. The other has a launch date.

## Remember

A target state says the thinking is finished. A radar says this is where the thinking stands, and here is how it changes. **Publish your current view, give it a cadence, and let the people around you move items on it.**
