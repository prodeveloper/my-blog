+++
title = 'The Test Data Decides Who It Works For'
date = 2026-12-01T09:00:00Z
draft = true
+++

I've been reading *Software Engineering at Google*, and the chapter on engineering for equity has a line that stuck with me: **we cannot expect the output to be valid if both the training data and the people building the software represent only a small slice of people.**

The book makes the point with facial recognition. I want to make it with something smaller, because the same mistake shows up in ordinary work every week.

## The Tailor Who Only Measured Himself

Picture a tailor who fits every new pattern on his own body. The suits look perfect in the shop. Then customers walk in who are taller, broader, older, or who sit in a wheelchair most of the day, and the suits pull and pinch in places he never thought to check.

He didn't set out to exclude anyone. **He tested on the only body he had, and the pattern quietly learned that body was everyone.**

Software works the same way. When I look at a feature and ask "who did we try this on?", the answer is often "us": people on fast laptops, good connections, one language, perfect eyesight, and an account with every permission switched on.

## Where It Hides in Normal Work

You don't need a machine learning model to fall into this. A few places I've seen it:

- **Test fixtures** built from one happy path customer, so the odd names, long addresses and missing fields never get exercised
- **Load tests** that model the busy hour in one time zone and miss everyone else
- **Rule sets** tuned on last year's data, which carried last year's blind spots forward
- **Review panels** drawn from the same small group, so everyone misses the same things

None of these feel like an equity problem in the moment. They feel like a deadline. That is the trap the book names: **we value speed and individual output, and nobody is held to account for who the product fails.**

## Slow Down on the Inputs

The authors argue we should be willing to delay a release to get more complete data. I agree, and I'd add that the slowdown is usually smaller than people fear. Adding a varied set of test users or records costs a day. Finding out in production that a whole group of people can't use the thing costs far more, and you often find out last, because those users simply leave.

**The cheapest place to fix bias is in the inputs, before anything is built on top of them.**

## Don't Hide Behind the Big Problem

The part of the chapter I found most useful is about accountability. There's a familiar line in these conversations: "We want to fix this, but how do we undo hundreds of years of history?" The book calls it what it is, a detour. It moves the talk somewhere philosophical and away from the things you control.

As an engineering manager, I can't fix history. I can ask:

1. Who is in the candidate pool for this role, and is it balanced?
2. After someone joins, who gets the stretch projects, and is that spread fairly?
3. Who did we test this feature on, and who did we leave out?

Those questions have answers I can check this week. **Accountability starts where your own decisions are, not where the problem is largest.**

## Remember

Whatever you test on becomes your definition of "normal". If the data, the testers and the builders all look alike, the product will fit them and pinch everyone else. Widen the inputs, take the small delay, and own the questions that sit on your desk.
