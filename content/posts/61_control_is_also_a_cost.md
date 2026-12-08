+++
title = 'Control Is Also a Cost'
date = 2026-12-08T09:00:00Z
draft = true
+++

I used to treat control as a feature by default. If I could choose every runtime setting, tune every dependency, and shape every deployment, I assumed I was giving the system a better chance to succeed.

Then I started noticing the bill that comes with control. It is not only a cloud bill. It is the time spent choosing, maintaining, explaining, patching, and recovering every option we decided to own.

*Software Engineering at Google* describes serverless systems as a trade-off rather than a destination. A managed platform can remove a large part of the operating burden, especially for a small team. The same platform can also impose constraints around state, startup, portability, and features. **Convenience is not free, but neither is control.**

## The Kitchen You Own

A home kitchen is flexible. I can buy any appliance, arrange it however I like, and replace a part when it fails. I also own the shopping, cleaning, maintenance, and late-night repair decisions.

A takeaway kitchen works differently. The menu is smaller. The tools are chosen for me. I cannot redesign the stove for one meal. In exchange, I can focus on feeding people instead of running a kitchen.

That is the useful distinction for infrastructure. A managed service is not automatically better than a container platform or a server I operate. It is better when its constraints match the job and the burden it removes matters more than the options it takes away.

## Buy the Ordinary Parts

Some technology decisions carry little competitive value, even when they are important. Provisioning capacity, moving logs, scheduling repeated work, and keeping a common deployment path healthy are necessary. They can still be ordinary.

I look for a managed default when these conditions are true:

- The workload fits the platform's model.
- The team can live with the platform's limits for the foreseeable future.
- The operating work can be handed over without losing the visibility I need.
- There is a clear route out if the relationship changes.

**A constraint is expensive only when it blocks an outcome I need.** A smaller menu is a feature when every useful choice is already on it.

## Keep Control Where It Changes the Result

The other side matters too. A platform can save effort while making the product shape harder to express. Stateful workloads, unusual performance needs, strict integration requirements, or unpredictable traffic may expose those edges quickly.

I do not solve that by rejecting abstraction. I decide where control earns its rent.

- Keep the business rules in code I own and can test.
- Push durable state into a service whose reliability and migration story I understand.
- Use common interfaces where they hide provider detail without hiding important behavior.
- Write down the exit path before a constraint becomes an emergency.

This is not about avoiding lock-in at any cost. Total portability can become its own expensive platform. **The goal is to preserve the choices that matter, not every choice that is possible.**

## Match the Platform to the Team

The chapter makes another point I keep coming back to: the right architecture depends on scale and context. A shared platform can spread management across many teams. A small team may gain more by letting a provider carry that work. A mature organization may prefer one common compute foundation because shared tooling and knowledge outweigh the savings from a separate stack.

That means architecture reviews should include a question about people, not only traffic:

> Which operating work is this team prepared to own for the life of this system?

If the answer is vague, control is likely being chosen by instinct. The system may run, but the team will spend its attention on machinery that never needed to be special.

## Remember

A platform should remove burden, not responsibility. We still need to understand failure modes, costs, data movement, and exit options. We just do not need to build every layer ourselves to earn that understanding.

**Choose the highest level of abstraction that still lets the system do its job.** Control belongs where it changes the outcome. Everywhere else, a good managed default is a form of focus.
