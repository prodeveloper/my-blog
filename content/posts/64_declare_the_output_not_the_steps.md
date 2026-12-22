+++
title = 'Declare the Output, Not the Steps'
date = 2026-12-22T09:00:00Z
draft = true
+++

I have a folder of scripts. Each one does a job: pull a file, check a list, build a report, move something from one place to another. They run on a schedule and most of them work. When one breaks, I open it and read what it was trying to do.

That last part is the problem. **The machine knows nothing about my scripts except when to start them.**

In *Software Engineering at Google*, the chapter on build systems shows the same shape at the scale of a whole codebase. The older tools let an engineer write a task. A task is arbitrary code. The buildfile is a script with XML wrapped around it. The book puts it plainly: strip the syntax and a task-based buildfile and a shell script are not that different.

That power is real. It is also what makes these systems hard to schedule.

## What the system cannot see

If task B and task C do not depend on each other, can they run at the same time? Maybe, unless both write to the same file, or both read a status file nobody declared. Since the system cannot see inside either task, it has two bad choices: risk the conflict, or run everything one step at a time. It usually picks the safe one, and a machine with several cores does the work of one.

Incremental builds have the same problem. A compile step does not need to rerun if its source files have not changed. But a task can do anything: download something, stamp a date, call a service. Without a declaration, the system has to assume the worst and rerun everything.

Then there is the small break. Task A expects a file that task B produces. Someone edits B to put the file somewhere else, or drops a dependency two steps down the chain. Nothing looks wrong until A runs, and then A is blamed for a change it never saw. **Hidden inputs turn other people's edits into your failures.**

## The tell is the clean build

The habit that gives it away is running everything from scratch before each build because the fast path cannot be trusted. The shortcut occasionally reuses a stale result, and after a few confusing afternoons people stop using it.

I recognise that habit in my own automation. A job runs fine for weeks, then produces something odd, and my first instinct is to rerun the whole chain by hand instead of asking what changed.

## Say what, not how

The answer in the book was to take power from the individual task and give it to the system. Buildfiles stopped describing steps and started describing artifacts: what to build, what it needs, and a small set of options. The system owns the how, which means it can own the schedule too.

The book calls this a functional view. Imperative code says "do this, then that". A functional program describes a result and leaves the order to the compiler. A build system fits that model well, because it is a function: source files in, binary out. Nothing in it needs a timestamp from the wall clock.

**Once the system knows the graph of outputs, it can run independent branches in parallel, skip anything whose inputs have not changed, and point at the broken edge instead of the victim at the end of the chain.**

## What this changes in my scripts

I am not going to rewrite my unattended jobs in a build tool. But the lesson transfers to a discipline I now try to apply to anything that runs without me:

- **Name the inputs.** Not "it reads whatever is in the folder", but the files, feeds or queries it needs.
- **Name the output.** One file, one record, one page. A job that produces several things for several consumers is several jobs.
- **Declare what it waits for.** If it needs yesterday's report, say so, and let the runner decide the order.
- **Make it safe to skip.** If the inputs have not changed, the result should be reusable without anyone reasoning about whether it is stale.

Those four lines are what turn a pile of scripts into something that can be scheduled rather than remembered. The alternative, which is closer to what I had, is a schedule that works because the order lives in my head.

## Remember

A script tells the machine what to do. A declared output tells the machine what will exist, and lets it choose how to get there. **The more you leave the order to the machine, the more it can parallelise, skip and explain.** What it cannot see is what it can only run one at a time.
