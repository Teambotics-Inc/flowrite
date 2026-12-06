# Flowrite

**An agent-agnostic writing protocol for attention-aware reading.**

Flowrite structures natural prose so it can be understood at two resolutions: the complete text and a sparse path of meaning-bearing **semantic anchors**. Its companion concept, **FlowRead**, describes the reader's ability to move between those resolutions without losing the argument.

**The writer routes attention. The reader decides where to spend it.**

## Why Flowrite?

Digital writing is easy to generate and increasingly difficult to navigate. A summary can remove necessary context; indiscriminate emphasis adds noise. Flowrite offers another approach: **retain the complete explanation while making its intellectual through-line easy to follow**.

Flowrite is a writing protocol, not a speed-reading technique, markup standard, or software product. It can be applied by human authors, AI assistants, editors, and documentation systems.

## How it works

A document written with Flowrite has two complementary layers:

| Layer | Purpose |
| --- | --- |
| **Full-resolution layer** | The complete prose, including reasoning, evidence, qualifications, examples, and nuance. |
| **Flow layer** | A limited set of emphasized statements and headings that conveys the essential through-line when read in sequence. |

Semantic anchors should communicate **claims and relationships**, not just highlighted keywords. They should remain accurate when read apart from surrounding prose.

Keep the conditions that change a decision with its anchor. If a key decision needs more context, tell readers what to check and point them to the full passage. For example, **Check the Rollout conditions section before opening sign-ups.**

For example:

**Flowrite:** **The bottleneck is human comprehension, not machine generation.** More text is useful only when readers can locate and evaluate what matters.

**Not Flowrite:** The **bottleneck** is human **comprehension**, not machine **generation**.

The first emphasis is a coherent proposition. The second requires the reader to reconstruct one.

## Three checks

1. **Strip Test** — Read only the headings, anchors, and essential labels. Do claims keep their important qualifications? Can readers find the full passage when a decision needs more context?
2. **Naturalness Test** — Remove the emphasis. Does the complete text still read well?
3. **Attention Test** — Does each anchor direct attention to meaning rather than decorate the page?

There is no required amount of bold text. **Emphasis density follows the argument, not a quota.**

## Use Flowrite with an AI assistant

Include this short instruction in your agent's writing guidance:

> Follow Flowrite. Write natural, complete prose and give readers a sparse path through it with meaningful headings and anchors. Keep each selected claim or decision together with the uncertainty, conditions, and exceptions that change its meaning. If a key decision needs more context than a short anchor can carry, point readers to the full passage and say what to check before acting. Read just the headings and anchors to check that they preserve the core argument. Then read the prose without emphasis to check that it still flows naturally.

See the protocol's [complete operational guidance](FLOWRITE_PROTOCOL.md#18-compact-instruction-for-agent-context) for the full criteria.

## Specification

Read **[Flowrite Protocol v0.2](FLOWRITE_PROTOCOL.md)** for the full guidance and examples. The [Strip Test pilot](evaluation/strip-test-pilot.md) records how the examples were checked.

## Project status

**v0.2 · Experimental.** The pilot checks what readers can infer from the highlighted path. Reading speed and overall comprehension would require a separate study.

### Contributing

Issues and pull requests are welcome for corrections, examples, accessibility considerations, and proposals to improve the protocol.

### Licensing

**No license has been selected.** A public GitHub repository does not itself grant permission to reuse, modify, or redistribute its contents. Licensing can be added once the project owner selects appropriate terms.

---

Maintained by **[TeamBotics Inc.](https://github.com/Teambotics-Inc)**.
