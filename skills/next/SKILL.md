---
name: next
description: Pick up the next item from a list of work items in the conversation and brief it. Use when the user says "next" or wants to move on to the next item after focusing on one or two.
disable-model-invocation: true
---

List: the given one; otherwise the most recent list of work items in the conversation.
Item: the given one; otherwise the first not yet done, dropped or deferred.

Respond in BLUF format.
Sum up the item: what it asks, why it matters, consequential facts, and its current position.
Note anything from the items already worked that changes it.
For decisions use SBAR, with a recommendation.
End with which item it is, how many remain, and the first step. Don't take it.
Don't name BLUF or SBAR, or their parts.
