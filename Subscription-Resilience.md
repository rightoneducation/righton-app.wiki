### The Observed Issues:

Production users are consistently observing issues with maintaining consistent connection to game sessions. Additionally, there have been reports of inconsistent rejoining functionality, as users try to get back into games that they have dropped from. Finally, there have been instances where users answer questions correctly but are not awarded points. 

## Investigations:

We have done a deep dive and have been able substantiate the following:

* Connectivity: We have noted repeated instances of users dropping from game sessions. This seems to stem from two major issues: network connectivity, and tap/app visibility.

* Rejoin: On rejoin, we have noted that users are running into issues either following the flow as intended, or gettng errors revolving around duplicate names in the session.

* Scoring: We have confirmed that in Morgan's case, she did indeed answer correctly and fail to receive the points.

## Causes:

There are a few overlapping issues here that are causing problems: 

1. Core Issue: AppSync Subscription Handling
2. Smaller, contained issue: Unsubscribe events leaking and not being resolved
3. Smaller, contained issue: Duplicate name being detected on rejoin
4. Smaller, contained issue: We currently do not have a way to detect drops in connection or backgrounding. 

## Core Issue: AppSync Subscription Handling

We have done some research on the way that AppSynch handles subscriptions, particularly around drops. Here's what we found:

AppSync, by design, doesn't have any polling mechanism from the client side. It simply pushes updates via subscription from the server onto the client. It does, however, send polling from the server to the client to try to detect a dead socket. Unfortunately, the timer on this poll is ~5 minutes, so it is not useful for a busy math classroom. Additionally, when rejoining from a dead socket, AppSync doesn't have a way of refreshing the client's state. By design again, AppSync requires a fresh fetch to rebuild the state. 

These two design implications represent the core of our issues: 

Firstly, we do not have a way to detect when a user's socket is dead. If their network drops them or they tab away, their socket will be suspended and the server will have no way of knowing. The client will then miss any events that are sent over to them but there will be no way of surfacing an event or an error. 

Secondly, when the user does reconnect, they will not be automatically caught back up.

The PostHog data shows us repeatedly that via both network and visibility, users are silently getting severed from the GameSession and then are unable to be caught back up to speed. 

## What Happened With Morgan:

Morgan's case was particularly revealing so I want to spend some time unpacking it. Morgan ran into two problems:

1. Firstly, when deleted from the game session, she was unable to rejoin because she kept getting a duplicate name messages.
2. Secondly, when she was in a game, she answered correctly but failed to receive points.

For the first issue, when Morgan gets deleted from the game session, she 
