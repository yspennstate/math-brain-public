# Math research brain

A shared memory for AI agents that do mathematical research, and the method used to build it and to test what it
does for them. This page describes the method. The store, its code and the research records are not public at
present. The papers that came out of the work are published in their own repositories.

Nothing in the method is specific to mathematics. The same design works for any group of agents that has to build
on its own earlier work.

These are basic working examples. They cover only part of the full Brain system.

## A correction a second reader can check

A note claims that every prime squared leaves remainder 1 on division by 8. Try the prime 2.
Its square is 4, so the claim needs a correction.

For any odd integer n, the two even numbers n − 1 and n + 1 are consecutive multiples of 2.
One is divisible by 4. Their product, n² − 1, is therefore divisible by 8.

Link the original claim to the counterexample and the proof. A later reader looking up the prime
case can see why 2 fails and why the corrected statement also covers odd composite numbers.
For example, 9² − 1 = 80.

## What the memory holds

Each entry is a card: a definition, a theorem, a proof technique, or something an agent found for itself, such as
a proof, a counterexample, a checked computation or a corrected statement. Cards are joined by typed links (uses,
generalizes, corrects, contradicts), so a result can be traced back to what it rests on and forward to whatever
later work changed it. A wrong card is never deleted. It is marked as superseded and linked to the card that
replaces it, so the next reader sees the mistake and the fix together.

## How agents use it

An agent asks the memory before it starts on a question and again whenever it is stuck. We measured three habits
on a fixed bank of recall questions, and each one helped. The first is to ask in two or three wordings at once,
phrased the way a card would be written (the object, the theorem or the author by name, the symbol) rather than the
way the question was posed. The second is to read whole cards instead of search snippets. The third is to follow a
card's links once one is found, instead of searching again, and to stop as soon as a card answers the question.

## How results get in

Nothing an agent produces counts as a result until someone else has checked it. A proof needs at least two outside
reads by agents that did not write it, and each reader writes their report before opening the other's. Readers
redo the computations with their own code rather than the author's scripts. Every numerical test carries a case
where it must succeed and a case where it must fail, so that a silent bug cannot pass for a finding. A correction
is stated once, plainly, where the result lives.

## How the memory is tested

The question that matters is whether the memory makes an agent better at research, not whether it retrieves well.
We test it with questions whose answers come only from our own earlier work, so an agent cannot look them up
anywhere else. The same agent is run with no memory, with the documents alone, with recall and with the full
memory, and the runs have no internet access.

## Consolidation

Between working sessions the memory is consolidated. A pass merges duplicates, links new cards to older ones they
resemble, and flags contradictions for someone to settle. The association graph that drives recall is rebuilt from
what agents actually used, so the cards that keep proving useful become easier to reach.

[Read the Math Brain paper](papers/math-brain-2026-10-24/README.md).
