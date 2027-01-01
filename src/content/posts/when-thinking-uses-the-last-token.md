---
title: The model ran out of tokens before its first word
description: A four-word reply took three model calls in our test. How Breatic continues a cut-off answer, handles unfinished tools, and remembers a step that wrote nothing.
date: 2027-01-01T21:27:00+08:00
category: Engineering
author: Breatic team
draft: false
---

What do you ask a model to continue when it hasn't written a word?

Our Agent used to have an [output limit of 16,384 tokens](https://github.com/orime-org/breatic/blob/333d40f4253732e1cd1679d69fa57b1a2a850928/config/agent.yaml#L132). On a reasoning model, thinking and the visible answer can draw from the same allowance. The model could spend the whole thing thinking. The person waiting for an answer got a truncation warning and a blank reply.

In [Breatic v0.0.59](https://breatic.ai/changelog/v0.0.59/) we raised [the requested ceiling to 128,000 tokens](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/config/agent.yaml#L149-L157). That number applies to one model call. The provider may stop earlier, and reasoning still counts. The context window has its own limit.

We still needed to handle a call that ends with `finishReason: "length"`. When it’s safe to continue, the Agent makes a fresh call and appends its text to the same reply. The tricky part was deciding what the next call should see.

## Three calls for four words

Here's a [scripted regression test](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/__tests__/agent/turn-takes-in-messages.test.ts#L412-L418). We control the stream so we can cut it at exactly the wrong moment. The short sentence makes it easy to spot a lost or repeated word.

| Call | Text on screen | Stop reason |
| --- | --- | --- |
| 1 | “Once upon a” | Output limit |
| 2 | None | Output limit |
| 3 | “time.” | Finished |

Call two spent its entire allowance thinking. The reader sees one assistant reply, “Once upon a time.” But that reply contributes four entries to the history we save for the model to replay on the next turn. Here they are, with the original question omitted and the space after “a” preserved.

```text
0  assistant  "Once upon a "
1  user       [continuation note]
2  user       [continuation note]
3  assistant  "time."
```

Those two consecutive `user` entries came from the Agent. Each note [identifies itself as an automatic instruction](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/agent/main-agent.ts#L111-L114). It asks the model to pick up at the last written word without repeating it. If there are no words yet, it asks the model to think briefly and answer.

Why is there nothing between the notes? Some providers require a signature to accept a reasoning block back in a later request. A block cut short can lack that signature. We [strip reasoning from the interrupted step](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/agent/main-agent.ts#L1423-L1437) and keep the words already written. On call two that leaves nothing.

That empty step is worth keeping. We record each call's contribution as a range of message indexes, with the end excluded. The three ranges are `[0, 1)`, `[2, 2)` and `[3, 4)`. The middle call took time and could cost money even though it contributed zero messages. Counting assistant messages would miss it. Counting user messages would invent two interruptions by a human.

## What if the cut lands inside a tool call?

In one test the model begins writing a request for a tool named `look`. Its arguments get this far before the stream ends.

```text
{"a": "half
```

The interface has already drawn the tool as running. The executor hasn't even received a complete request. If we just ask the model to continue, the reader can get a complete answer with a spinner still turning above it.

Before the next step starts, we close that unfinished call with a `never_ran` error. The model can issue a fresh request in smaller pieces. If the step produced a complete tool call, [the automatic continuation path](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/agent/main-agent.ts#L1330-L1340) doesn't run. A length limit alone tells us too little to safely repeat an action.

## When to stop

Each continuation costs another round trip and can add to the bill. We allow up to three automatic continuations across the turn. They share the Agent's [40-step budget](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/config/agent.yaml#L6-L7) with other work. After four consecutive cuts, or sooner if we reach the step limit, we show a single notice inviting the person to send “continue.” Pressing Stop cancels automatic continuation. A new message that arrives between calls can steer the next one.

## Reproduce the cuts

With the dependencies installed at `v0.0.59`, run this from the product repository root.

```sh
pnpm exec turbo run test --filter=@breatic/server -- \
  src/__tests__/agent/turn-takes-in-messages.test.ts \
  -t 'a call cut at the output limit'
```

The [eight tests](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/__tests__/agent/turn-takes-in-messages.test.ts#L372-L469) use scripted streams. They check what we send back to the model, what we save, and what the interface receives. They can't guarantee that a live model will obey “don't repeat yourself”.

For a live blank reply, we start with [the call's finish reason and usage](https://github.com/orime-org/breatic/blob/b1a1a83615dcd97e80528425a80d4124d9b1ef9d/packages/server/src/agent/main-agent.ts#L1215-L1233). If the provider reports `length`, compare the reported output tokens with the requested ceiling and check how many went to reasoning, if that breakdown is available. A cut well below the requested ceiling is a reason to check which backend served the call before raising that number again.
