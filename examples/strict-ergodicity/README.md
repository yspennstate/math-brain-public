# Strict ergodicity and positive entropy

This [reading graph](connections.json) follows a problem raised by Michel Herman in [§4.10 of his 1998 ICM article](https://emis.de/ft/10214#page=6). Must a smooth diffeomorphism on a compact connected manifold have zero topological entropy if every orbit is dense and there is just one invariant probability?

## Three paths through the graph

| Start | Follow | What to test |
| --- | --- | --- |
| `hm` | `ue`, `eq`, `full` | When the invariant probability is unique, full support and minimality are equivalent. A proper closed invariant subset would carry another law by orbit averaging. |
| `hm` | `var`, `sign`, `zero` | Positive entropy requires both positive and negative exponents by Ruelle’s inequality in the two time directions. If no exponent were zero, closing would give a periodic orbit. |
| `hom` | `sun`, `center`, `rel` | Study invariant probabilities above the same base dynamics. Determine exactly where a proof uses an absence of zero fiber exponents. |

These paths help distinguish the questions in the literature. [Rodriguez Hertz and Rodriguez Hertz](https://www.fing.edu.uy/~jana/www/publications_files/2006dcds.pdf#page=4) ask for a uniquely ergodic smooth system of positive entropy. Their formulation permits proper support. [Lin and Tian](https://arxiv.org/abs/2608.15825) realize prescribed entropy data on a minimal subsystem with fixed points elsewhere. [Sun](https://arxiv.org/abs/0812.2944) explains how minimal positive-entropy examples can admit additional invariant probabilities. His [further result](https://arxiv.org/abs/0906.1806) specifies hypotheses for realizing intermediate entropies.

## Reading a link

The 26 entries have stable identifiers. Each of the 54 links gives a source, a relation and a target. Links marked `tests`, `tested_by`, `motivates` or `connects` indicate questions to investigate. They do not assert logical implication. In particular `open` records a gap. This graph makes no claim of a resolution.

Prepared with OpenAI Codex from the cited mathematical sources.
