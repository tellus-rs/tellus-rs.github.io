+++
title       = "Message delivery"
description = "What tellus guarantees about delivering messages: at most once, in order per sender, and dead letters for the rest."
weight      = 4
+++

`tell` puts a message into an actor's mailbox and returns. It never blocks, and it never reports
whether the message arrived. This page explains what tellus guarantees about delivery and what it
deliberately does not.

## At most once

A message is delivered at most once. tellus never sends it twice, and it never retries. It can
fail to deliver a message for two reasons:

- The actor has terminated. Its mailbox is closed, and the message cannot enter it.
- The actor has a bounded mailbox, and the mailbox is full.

In both cases tellus drops the message and logs it at warn level as a dead letter, with the actor
ID and the message type. A message which was delivered can still go unprocessed: when the actor
stops before it gets to the message, the message is dropped with the rest of the mailbox and the
stash. When an actor fails while handling a message, that message is consumed and not delivered
again, not even to the restarted actor.

A full mailbox still takes two kinds of messages the actor asked for itself: the reply to a
`ReplyTo` it created with `context.reply_to`, and the output of a future it piped with
`pipe_to_self`. An actor which waits for one would wait forever if it were dropped, so tellus
enqueues it past the capacity. It still counts against the capacity, so ordinary messages are
dropped until the actor has worked its mailbox back under it. A
[`Host`](@/docs/how-to/passivate-idle-entities.md) enqueues the messages it buffered while
passivating an entity the same way, into the entity's next incarnation.

At least once would need acknowledgments and redelivery, and with them deduplication in every
receiver. tellus leaves that to the protocols which need it, built from messages. `ask` provides
the acknowledgment part: the caller learns whether a reply came. Redelivery is up to the caller.

## In order per sender

Messages from one sender arrive in the order they were sent. If the group tells a device
`Record(21.5)` and then `Record(22.0)`, the device handles them in that order, and its last
reading is 22.0. There is no order between different senders. Two actors which record a reading
at the same time cannot know whose message the device handles first.

## Request and response

`ask` sends a message which carries a `ReplyTo` and waits for the reply, at most for a given
timeout. It resolves exactly once: with the reply, or with an error. The error says what went
wrong, for example that the mailbox was full, that the actor has terminated, that the timeout
elapsed, or that the `ReplyTo` was dropped without a reply. The reply is delivered at most
once, too: a reply after the timeout is a dead letter.

Between actors, a `ReplyTo` from `context.reply_to` has no such error. A reply the responder never
sends, or one lost on its way from another node, is never reported. An actor which must notice a
missing reply declares `type Timers = Timed`, starts a
[timer](@/docs/tutorials/getting-started/stale-readings.md) per request and cancels it once the
reply has arrived.

## Stashing

An actor with `type Stash = Stashed` can defer a message it cannot handle yet: `context.stash`
keeps it, and `context.unstash_all` hands everything stashed back to the run loop. The stashed
messages come back in the order they were stashed, ahead of everything in the mailbox, and only a
stop by the parent comes before them. Among them, the order per sender holds. See
[Defer messages while an actor waits](@/docs/how-to/defer-messages.md).

The items one `unstash_all` hands back form a drain. An `unstash_all` made during a drain is held
until the drain is over. It then takes effect at once if the stash has shrunk since the drain began,
and otherwise once one item from the mailbox has been received. An actor which stashes every item
again, as a retry loop does, hence waits for its next message instead of draining forever. A drain
thus cannot starve the mailbox.

The stash has the capacity of the mailbox: unbounded with an unbounded mailbox, `n` with a mailbox
bounded to `n`. It counts the stashed items, the unstashed ones not received yet and the requests
made so far. A full stash hands the message back to the actor instead of dropping it. A stashed
message has left the mailbox and frees its capacity, so a bounded actor holds at most twice its
capacity in ordinary messages, mailbox and stash together. A stashed message counts whatever its
origin, so a `reply_to` reply or the output of a piped future, which pass a full mailbox, does not
pass a full stash.

## Terminated signals bypass the capacity

A terminated signal, which tells a watcher that a watched actor has terminated, bypasses the
capacity of a bounded mailbox. A full mailbox never drops it; only `unwatch` or the watcher's own
termination does. Unlike a `reply_to` reply or the output of a piped future, which pass a full
mailbox but count against its capacity (see above), a terminated signal does not count at all. The
same holds for the stash: a terminated signal skips its capacity and does not count. The signal
also arrives behind every message the terminated actor delivered to the watcher, which is the
[death watch ordering guarantee](@/docs/explanation/death-watch-ordering.md).

## Across nodes

With the `cluster` feature, `tell` and `ask` work the same on a reference to an actor on another
node. At most once and the order hold across nodes as well, with the additions below. Terminated
signals keep their ordering guarantee only when they report a real termination, see
[the death watch ordering guarantee across nodes](@/docs/explanation/death-watch-ordering.md#across-nodes).

A message to another node is still delivered at most once. Besides a terminated actor and a full
mailbox, the network adds its own reasons to drop it:

- The node is unreachable or gone.
- The queue of outgoing messages for that node is full.
- The message cannot be encoded for that node.
- The encoded message is larger than the maximum frame size.
- The receiving node cannot decode it.

tellus logs each of these as a dead letter, too.

One failure to decode is no dead letter. The codec, postcard, has no limit on nesting. A message
nested deeper than the receiving node can decode overflows the stack of the thread reading it, and
that aborts the receiving node's process. So limit the depth of input taken from outside, such as
a JSON document a client sent, before it goes into a message.

The order holds per sender and recipient. When a connection breaks, tellus reconnects and delivers
the messages queued meanwhile, in order. It does not replay the messages that were already handed to
the broken connection, so some of them may be lost. Across a reconnect, messages hence arrive in
order, with gaps: never reordered, never duplicated, possibly missing.

`ask` crosses nodes through the same API, and the `ReplyTo` travels inside the message. It still
resolves exactly once, at the latest at its timeout, and the reply stays in order with the other
messages the responder sends the asker. Noticing a `ReplyTo` that was dropped without a reply is
only best effort across nodes, so such an ask may end with its timeout instead. A full queue toward
the actor's node fails an ask as `AskError::MailboxFull`, and an unreachable node as
`AskError::ActorTerminated`. Three errors exist only for remote requests: the message cannot be
encoded, it is too large to send, or this node's endpoint has not been started. Encoding and size
errors are not transient: retrying the unchanged request fails again.

## What this means for your code

Design protocols for loss, all the more across nodes. When a message matters, let the receiver
confirm it, typically with `ask`, and decide what to do when the confirmation does not come. When an
actor must not lose its state with a failure or a restart of the process, make it
[event-sourced](@/docs/explanation/event-sourcing.md). When a producer can outrun a consumer, use a
protocol which lets the consumer pull its work, as described in [Apply
backpressure](@/docs/how-to/apply-backpressure.md).