# Mike Hodgen

In January 2020 the machines arrived at the solar-powered microfactory we had built in San Diego. Weeks later live events went dark worldwide, a festival apparel brand lost 80% of its revenue in a month, and there was a brand new factory to feed. I retitled myself Chief AI Officer that year and spent the next four rebuilding the company around it. We kept every employee.

I am a fractional Chief AI Officer in San Diego. I design the system, then I build it.

## How I build

**AI goes on last.** Schema, ingest, reconciliation, permissions, and a state machine that survives a partial failure all come first. Build in that order and the model is a thin layer you can swap. Build it in reverse and the model is load-bearing, which is how demos become outages.

**Every system stops for a human, and autonomy is earned per task type.** The approval is a database row: approved, edited, or rejected, with the correction stored beside it. That table is a readiness metric and a training set at the same time. A loop widens only after its own accuracy clears a bar over real volume, one task type at a time.
[Why every system I ship stops](https://hodgen.ai/blog/human-in-the-loop-by-design)

**The kill switch exists before the system runs.** One flag, default off, checked above anything that can spend money or reach a customer. Anything that executes before the check only looks gated in the diff.
[Where I pull the plug](https://hodgen.ai/blog/where-i-pull-the-plug-on-ai)

**Invariants live in the database.** Double-entry enforced by Postgres triggers means no service, no script, and no future agent can write an unbalanced entry. Idempotency keys live there too, because a retry is not a new payroll run.
[Idempotent writes for payroll](https://hodgen.ai/blog/atomic-idempotent-financial-writes-postgres-rpc) · [A database per client, by default](https://hodgen.ai/blog/client-data-isolation-by-default)

## The one I got wrong

I built an autonomous ads system that reported wins it had never verified. Nothing crashed, which is exactly why it ran that way for days. A monitor that cannot distinguish "verified good" from "never ran" has to report nothing at all, and mine did not.

The write-up is public, on my own domain, under my name:
[When the AI lies about success](https://hodgen.ai/blog/the-ai-that-lies-about-success) · [Silence is not success](https://hodgen.ai/blog/silence-is-not-success-honest-heartbeats-monitoring)

I publish the failures because the ones I have not hit yet are the expensive ones. Two more, both bugs that cost me a day and now cost you nothing:
[Supabase RLS infinite recursion (42P17)](https://hodgen.ai/blog/rls-recursion-bug-that-looked-like-broken-login) · [The OpenTelemetry counter that multiplies your metrics](https://hodgen.ai/blog/opentelemetry-cumulative-counter-trap)

## What the tooling actually costs

I run my own OpenTelemetry board over every Claude Code session, so I can answer this with a number instead of an adjective. Over 11 weeks this summer: **354 commits across 33 projects, for $2,580 of model spend.**

Cost per unit of shipped work is the metric I manage. Lines of code is not, because with agents in the loop lines are nearly free, and a number that only goes up is not a number you can steer by. Two honest notes on the instrument: about 70% of my sessions launch from a workspace root and collapse into one bucket, so the project count is low, and the window is a summer, not a career.
[A full quarter of proof](https://hodgen.ai/blog/1900-commits-one-quarter-solo-studio) · [The stack behind every build](https://hodgen.ai/blog/the-stack-behind-every-build-primitives)

## Why this profile has one repo

93 of my 94 repositories are private and will stay that way. They run client operations and hold company IP that is not mine to publish. The public trail is the writing: **311 live posts** at [hodgen.ai](https://hodgen.ai), each technical piece paired with a plain-English version, first person, about systems I built and still run.

## Before the telemetry existed

I co-founded a DTC festival fashion brand and ran it for a decade.

- **2015.** Two people, $200 of fabric, hand-sewing in an apartment, launched on Etsy.
- **2017.** Built the microfactory in San Diego. Handmade, local, 0.5% defect rate.
- **2021 to 2023.** Ran the company on AI as its CEO, not as an advisor to one. Product, SEO, pricing, and inventory each got a layer.
- **2024.** +38% revenue per employee, 42% less manual ops time, 4,500+ products, 10 people.
- **2026.** Handed the CEO seat to my co-founder. I build for other companies now.

Since then: finance and RIA, packaging, window and shade operations, security staffing, e-commerce, legal, telehealth, fitness, proptech, devtools. I do not name clients, which is the same reason the repositories are private.

**Stack.** TypeScript, Next.js, React, Postgres and Supabase with RLS first, Vercel, Claude and Gemini including realtime voice, Python, OpenTelemetry.

**Elsewhere.** [US Chamber of Commerce](https://www.uschamber.com/co/good-company/launch-pad/how-3-brands-tapped-technology-to-slay-inventory-overhang) · [Insomniac](https://www.insomniac.com/magazine/freedom-rave-wear-is-the-new-face-of-rave-fashion/)

## Reach me

[hodgen.ai](https://hodgen.ai) for the writing · [hodgen.ai/book](https://hodgen.ai/book) for my calendar
