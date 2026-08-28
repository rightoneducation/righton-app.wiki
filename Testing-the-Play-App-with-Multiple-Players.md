*How to test with more than one student at a time. Short version: give every player its own browser storage — no installs needed.*

---

## Why this matters

The Play app stores **one player identity per browser storage area** (localStorage): the team, current answer/hint, score, and progress all live under a single key. This is intentional — the app assumes **one student = one device** (see [[Subscription Resilience — Appendix|Subscription-Resilience---Appendix]], *"1:1 devices mean a single writer per team"*).

So if you open **two tabs in the same browser** and try to join as two players, they share one identity: the second player silently lands on the **first player's team** (only one team shows up), and their answers/scores overwrite each other. That's the architecture working as designed — not a bug.

## The rule

**Every concurrent test player needs its own browser storage context.** Use whatever you already have — no new browsers or extensions required.

## How to do it — pick one

1. **Two devices** *(recommended, most realistic)* — e.g. a laptop and a phone/tablet, or two laptops. This mirrors a real classroom most closely.
2. **Two browsers on one machine** — e.g. Chrome for player 1, Safari for player 2. Each browser keeps its own storage.
3. **One normal window + one private/incognito window** — quickest way to test two players on a single machine. Use exactly **one normal + one private** window; multiple incognito tabs/windows in the *same* private session share storage, so they'd collide too.

**For 3+ players:** combine the above (e.g. two devices × two browsers), or use your browser's built-in **profiles** (also no install).

## Don't

Don't run two players in **two tabs of the same browser window** — they share storage and won't behave as separate players.

## Quick sanity check

After both players join, the host roster (and the game session in AWS) should show **two separate teams**. If only one appears, your two "players" are sharing a storage context — separate them using one of the methods above.
