# Subscription Resilience

*A plain-language summary of the connection problems in the student game, what caused them, and what we did about them. For the engineering detail and code, see **Subscription Resilience — Appendix**.*

---

## The Observed Issues

Production users have consistently reported trouble staying connected to game sessions. Three symptoms in particular kept coming up:

1. **Dropping out of games** — students lose their connection mid-game and stop advancing with the class.
2. **Trouble rejoining** — students who drop can't always get back in; some hit a "duplicate name" error.
3. **Missing points** — students answer correctly but aren't awarded points.

These are the issues this work set out to understand and fix.

## How We Investigated

Rather than guess, we gathered evidence from three independent sources and cross-checked them:

- **PostHog analytics** — event-by-event timelines of what each student's app actually did, across three real classroom sessions (a ~43-student session on June 23 and Morgan's two games on June 24).
- **Session replays** — screen recordings of the actual student experience, so we could see exactly what a child saw and tapped.
- **Database forensics** — direct inspection of the game/team records to confirm what truly happened on the backend versus what the app displayed.

Where the three sources agreed, we treated a finding as confirmed. This is how we were able to move from "students are dropping" to a precise, mechanical explanation of *why*.

## What We Found

The symptoms trace back to a few overlapping causes. One is the core architectural issue; the rest are smaller, self-contained bugs that amplified it.

### Core issue: how AppSync handles a dropped connection

The game keeps every student's screen in sync using a live connection (a "subscription") to our backend, AWS AppSync. When the teacher advances the game, the new state is pushed down that connection to every student instantly. It works well — until the connection breaks.

Two design realities of AppSync are at the heart of our problems:

1. **A broken connection is not detected quickly.** AppSync only declares a silent connection "dead" after a roughly **5-minute** timeout — and the part of the app responsible for noticing this **goes to sleep when a student backgrounds the tab** (switches apps, locks the screen, gets a notification). On a phone, backgrounding also tends to sever the connection outright. So when a student tabs away — extremely common in a classroom — their connection can die *silently*, and nothing notices for minutes, if at all.

2. **There is no automatic catch-up.** AppSync does not replay messages a student missed while disconnected. By design, the only way to recover is for the app to **re-fetch the current state**. Our app didn't do that — so a student who missed a phase change while away simply stayed stuck on the old screen.

Put together: a student backgrounds the app for ninety seconds, the teacher advances the game, those updates are lost, and when the student returns the app still *thinks* it's connected and shows the wrong screen. The PostHog data shows this happening repeatedly, via both network blips and tab-backgrounding.

### Smaller contributing bugs

- **Leaked connections.** Every time a student refreshed or rejoined, the app opened a *new* live connection without closing the old one. Over time these stacked up, causing duplicate and racey updates.
- **The rejoin "duplicate name" trap.** A student who had already joined could end up back on the join screen and re-enter their name — which collided with their *own* still-present team and hard-blocked them with a "duplicate name" error, with no way back in. (This was the lockout seen in the June 23 session.)
- **No visibility.** Most importantly, we had **no way to see any of this happening.** Dropped connections were completely invisible to us — we could only infer them after the fact from missing events. We were flying blind.

### Technical Implementation

- [The apply gate and ordering cursor](Subscription-Resilience---Appendix#the-apply-gate-and-ordering-cursor)
- [The version probe (lightweight polling)](Subscription-Resilience---Appendix#the-version-probe-lightweight-polling)
- [Conditional self-managed re-establish](Subscription-Resilience---Appendix#conditional-self-managed-re-establish)
- [Resync triggers](Subscription-Resilience---Appendix#resync-triggers)
- [Leaked-subscription fix (P1)](Subscription-Resilience---Appendix#leaked-subscription-fix-p1)
- [Observability events](Subscription-Resilience---Appendix#observability-events)

## What Happened With Morgan

Morgan's June 24 games were especially revealing, because they showed two *different* failures — and neither was actually a "duplicate name" problem.

**Game 1 — stuck and out of sync.** Morgan's connection went silently dead (the core issue above). She missed several phase transitions and fell behind the class, and could only recover by manually rejoining. This is the "dropping out of games" symptom in its purest form.

**Game 2 — the "ghost."** This one explains the missing points. During setup, the teacher removed Morgan's team from the session (we were testing that feature). Normally the app would receive a "your team was removed" message and send the student back to rejoin. But Morgan's connection was already dead from backgrounding, so **that message never arrived.** Her app kept running as if nothing had happened — but she no longer had a team on the backend. So when she answered correctly, the points had no team to attach to. She played the entire game as a "ghost": correct answers, zero points, invisible to the teacher's roster.

The lesson from Morgan: a single missed message, on a connection we couldn't tell was dead, quietly turned a normal student into a broken one. Both of her problems share the same root cause as everything else — **a connection that dies without anyone knowing.**

### Technical Implementation

- [Ghost-team guard](Subscription-Resilience---Appendix#ghost-team-guard)
- [Absolute, self-healing scoring](Subscription-Resilience---Appendix#absolute-self-healing-scoring)
- [Conditional self-managed re-establish](Subscription-Resilience---Appendix#conditional-self-managed-re-establish)

## What We Considered

Before settling on an approach, we surveyed the full range of options — from the simplest possible change to a complete re-architecture — and weighed each on effort, cost, risk, whether it needs a new vendor or server, and whether we could ship it in time for the next sessions:

- **Constant polling** (ask the server for state every few seconds) — simple and reliable, but adds steady network load and loses the instant feel of live updates.
- **A different live-connection technology** (Server-Sent Events, or an MQTT message broker) — more control, but each means new server infrastructure to build and maintain.
- **A paid real-time service** (e.g. Ably/Pusher) — buys reliability off the shelf, but adds an ongoing vendor cost and a new dependency.
- **A dedicated game-server framework** (e.g. Colyseus) — the most robust long-term option; it would also solve rejoin and scoring natively. But it's a substantial rebuild — the right destination only if real-time becomes core to the product.
- **A local-first / offline-sync model** (CRDTs) — powerful, but a poor fit for a teacher-driven game where the server is the single source of truth.

**What we chose: the "catch-up" pattern (AWS's own recommended approach for AppSync).** It keeps our existing connection for instant updates and simply **re-fetches the truth whenever the connection is in doubt.** It needs **no new vendor, no new server, and no backend changes**, carries the lowest risk, and was deliverable in time for the next classroom sessions. The bigger options above remain documented as future upgrades if our real-time needs grow.

## What We Did

The guiding principle: **the live connection is an optimization, but the database is the source of truth.** The moment we have any reason to doubt the connection, we stop trusting it and re-fetch the truth. Concretely:

1. **Observability first.** We added tracking that makes connection drops, recoveries, and tab-backgrounding **visible in our analytics**. This was deliberately the first thing we shipped: even before fixing anything, we wanted to be able to *see* what's happening in a live classroom. We can no longer be blindsided.

2. **Automatic catch-up.** When a student returns to the app, reconnects, or on a quiet background check, the app now **re-fetches the current game state and catches the student up** — instead of trusting a connection that may be dead. This is the headline fix and directly addresses the "stuck and out of sync" symptom.

3. **We manage reconnection ourselves.** Rather than hope AppSync revives a dead connection, the app now **rebuilds the connection itself** the moment it detects it has fallen behind. We trust the connection while it's healthy and take over the instant it isn't.

4. **Durable scoring.** Points are now recorded in a way that **can't be lost** to a dropped connection or a backgrounded app, and **can't be double-counted** on rejoin. If a score write fails (e.g., the student backgrounds mid-submit), it automatically heals on the next catch-up. This fixes Morgan's missing-points class of problem.

5. **Rejoin fix.** The "duplicate name" trap is closed — a returning student is now recognized as themselves and reconnected to their existing team instead of being blocked.

6. **Ghost protection.** If a catch-up reveals a student's team has been removed, the app now correctly sends them to rejoin instead of letting them play on as a ghost.

### Technical Implementation

- Observability first → [Observability events](Subscription-Resilience---Appendix#observability-events)
- Automatic catch-up → [The apply gate and ordering cursor](Subscription-Resilience---Appendix#the-apply-gate-and-ordering-cursor), [The version probe](Subscription-Resilience---Appendix#the-version-probe-lightweight-polling), [Resync triggers](Subscription-Resilience---Appendix#resync-triggers)
- Self-managed reconnect → [Conditional self-managed re-establish](Subscription-Resilience---Appendix#conditional-self-managed-re-establish)
- Durable scoring → [Absolute, self-healing scoring](Subscription-Resilience---Appendix#absolute-self-healing-scoring)
- Rejoin fix → [Rejoin / duplicate-name fix](Subscription-Resilience---Appendix#rejoin--duplicate-name-fix)
- Ghost protection → [Ghost-team guard](Subscription-Resilience---Appendix#ghost-team-guard)

## What To Expect

We want to be honest about this: classroom networks are genuinely difficult, and we **can't promise 100% elimination** of every drop. What we can say is:

- The most common failure modes — backgrounding and short network blips — are now **recovered automatically**, usually within seconds.
- Lost points are addressed at the root, so a correct answer should reliably count.
- Crucially, if problems *do* recur, **we will now see them** in our analytics in real time, rather than discovering them days later from a parent or teacher report. That turns every future incident from a mystery into something we can diagnose and fix quickly.

In short: meaningful, targeted improvements for the next sessions — plus the instrumentation to keep improving with confidence.

## Next Steps

1. **Verification** — local and real-device (iPad) testing of the backgrounding, reconnect, scoring, and team-removal scenarios, followed by a multi-student stress test that simulates a full classroom with connection churn.
2. **Live monitoring** — during the next classroom sessions, we'll watch the new analytics to confirm catch-ups are firing and drops are recovering, and to measure any residual issues.
3. **Iterate** — use what the monitoring shows to prioritize any follow-up hardening.

*For the technical implementation — the connection lifecycle, the catch-up mechanism, the scoring model, and the specific code changes — see **Subscription Resilience — Appendix**.*
