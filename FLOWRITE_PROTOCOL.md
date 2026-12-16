# Flowrite Protocol

**Version:** 0.3 candidate\
**Status:** Draft for evaluation; v0.2 remains the current published baseline  
**Purpose:** Agent-agnostic protocol for producing text that supports fast, selective human comprehension without sacrificing access to full context.

---

## 1. Core Idea

**FlowRead** is a human reading behavior in which the reader moves quickly through a document by following deliberately placed semantic cues, while retaining the ability to drop into full-resolution reading wherever needed.

**Flowrite** is the authoring protocol that enables FlowRead.

A response written with Flowrite contains two useful reading resolutions at the same time:

1. **Full-resolution layer** — the complete prose, including reasoning, nuance, evidence, qualifications, and context.
2. **Flow layer** — a distributed set of semantic anchors that exposes the essential through-line of the text to a reader moving rapidly through it.

The goal is not merely to make text shorter, easier, or more visually attractive.

The goal is to create **an attention path through the full text**.

---

## 2. Primary Principle

> **Construct a secondary semantic pathway through the response such that a reader following primarily the emphasized elements can reconstruct the core argument, while the complete prose remains natural and fully readable.**

Flowrite treats formatting as part of information architecture, not decoration.

---

## 3. What Flowrite Is Not

Flowrite is **not**:

- random bolding of important-looking words;
- highlighting keywords for visual variety;
- converting every paragraph into bullets;
- summarizing the response before presenting the response;
- shortening everything into fragments;
- removing nuance in the name of speed;
- emphasizing entire paragraphs;
- bolding so much text that emphasis loses meaning;
- conventional speed-reading instruction;
- a substitute for clear writing.

If everything is emphasized, **nothing is routed**.

---

## 4. The Flow Layer

The Flow layer should preferentially mark **semantic anchors**, not isolated vocabulary.

Good anchors often contain:

- the main claim;
- a consequential distinction;
- a causal relationship;
- a decision or conclusion;
- a change in direction;
- an important constraint;
- a definition necessary for what follows;
- a surprising or counterintuitive finding;
- the consequence of preceding reasoning;
- the next action when action is relevant.

Prefer meaningful phrases such as:

> **The bottleneck is human comprehension, not machine generation.**

rather than disconnected emphasis such as:

> The **bottleneck** is human **comprehension**, not machine **generation**.

The first creates a semantic unit. The second creates visual noise.

---

## 5. Write for Two Reading Speeds

Every substantial response should work under two behaviors.

### Full Read

The reader proceeds normally and receives the complete reasoning and context.

### FlowRead

The reader's eyes move primarily between:

**heading → semantic anchor → semantic anchor → semantic anchor**

and enter the surrounding prose only when more resolution is needed.

A FlowReader should not need to consciously hunt for important information. **The document has already performed part of that selection upstream.**

---

## 6. Preserve the Through-Line

Semantic anchors should collectively preserve the document's logical movement.

For argumentative or explanatory writing, the Flow layer should ideally expose something resembling:

**context → claim → reason → distinction → implication → conclusion/action**

Not every response requires every stage.

The important requirement is that the emphasized elements have **relationships**, rather than existing as unrelated highlights.

When read sequentially, they should tell a compressed version of the same intellectual story as the complete text.

---

## 7. Emphasis Rules

Use emphasis deliberately and sparsely.

### Prefer

- short semantic phrases;
- complete claims when the claim itself matters;
- contrasts where the distinction carries meaning;
- conclusions embedded naturally inside prose;
- phrases that remain intelligible when encountered at speed.

### Avoid

- emphasizing generic nouns;
- emphasizing obvious introductory language;
- multiple competing emphasized fragments in every sentence;
- long blocks of bold text;
- mechanically bolding the first sentence of every paragraph;
- predictable formatting patterns unrelated to semantic importance.

There is **no fixed percentage of text that must be emphasized**. Density should follow information structure.

For everyday writing—including assistant replies, project updates, and explanations—choose a path proportionate to the task. A short reply may need one anchor or none; a dense update may need headings, several anchors, and a cue to a full passage. Do not add emphasis to meet a quota.

---

## 8. Progressive Resolution

Flowrite should support progressively deeper inspection.

A useful hierarchy is:

**Title / heading**  
↓  
**Flow anchors**  
↓  
Full prose  
↓  
Evidence, examples, technical detail, or sources

The reader chooses how far down the resolution stack to travel.

This preserves human agency: **the writer routes attention; the reader decides where to spend it.**

---

## 9. Do Not Break the Full-Reading Experience

Flowrite must still read naturally when every word is read.

Do not write awkward sentences merely to manufacture bold fragments.

Do not repeat a point in normal prose simply because it was emphasized.

Do not turn emphasis into an annotation layer that constantly interrupts the writing.

**The best Flowrite should feel like good writing even to someone unaware that the protocol exists.**

---

## 10. Match Structure to Complexity

Do not over-format simple answers.

A two-sentence answer may need no Flow layer at all.

A longer explanation may benefit from several anchors.

A complex analysis may require headings, anchors, and deeper supporting material.

**Flowrite is an attention-allocation protocol, not a formatting quota.**

---

## 11. Preserve Nuance

Compression must not create false certainty.

Do not emphasize a simplified claim if qualifications elsewhere materially change its meaning.

Keep a claim or action together with the details that change its meaning. Include who can act, what they may or must do, and any material negation, uncertainty, threshold, condition, or exception. Use the shortest wording that preserves the meaning.

### Examples

- **Decision with a condition.** **Open sign-ups only if at least four of the five pilot teams finish setup without help.** The threshold belongs with the action.
- **Uncertain evidence.** The walkthrough suggests setup is possible, but **the pilot has not established whether new users can finish setup alone.** The path preserves what the evidence leaves open.
- **Decision that needs the full passage.** **Check the Rollout conditions section before opening sign-ups.** The full passage gives the requirements and exceptions for each region.

### Point to the full passage

When a key decision needs more context than a short anchor can carry, give readers a cue to the full passage. Name the decision and tell readers what to check before acting. Put the cue beside the passage or name the section. In a view that hides the surrounding prose, provide a way to reveal it.

A cue marks where the reader needs to continue in the full text. The cue and the anchors around it must leave the decision conditional.

### Everyday writing examples

**Project update source:** “We can open sign-ups Monday in Canada and the US. Keep Quebec closed until Legal approves the translated consent text.”

- **Weak path:** “Open sign-ups Monday.” This drops the regions and the Quebec gate.
- **Candidate path:** “Open sign-ups Monday in Canada and the US. Keep Quebec closed until Legal approves the translated consent text.”

**Dense decision source:** “Start with five teams. Open sign-ups only if four teams finish setup without help and support can cover every launch region. Leave a region closed if local training materials are still pending. The checks apply again when a region is added later.”

- **Weak path:** “Start with five teams; open sign-ups after four finish setup.”
- **Candidate path:** “Start with five teams. Open sign-ups only after four unassisted setups and confirmed support for each launch region; keep any region with pending training materials closed. Repeat the checks when adding a region.”

These are illustrative examples, not prescribed wording. When the full condition set cannot fit naturally in the path, name the passage and make clear what must be checked before acting.

---

## 12. Flowrite Self-Test

Before finalizing a substantial response, mentally perform the following test:

### The Strip Test

Imagine removing everything except:

- headings;
- emphasized semantic anchors;
- essential labels where necessary.

Then ask:

> **Could a competent reader reconstruct the core argument, explanation, or recommendation from what remains?**

Then check each selected claim or action:

- Can the reader tell who can act, what they may or must do, and which conditions or exceptions change the decision?
- Does each claim keep the evidence limits and uncertainty that affect its meaning?
- Where the path refers readers to the full passage, can they find it and tell what to check before acting?

Fix any materially different reading. If the path takes up nearly the whole response, trim lower-priority anchors and keep the qualifications on the claims that remain.

---

The candidate procedure and provisional thresholds for a reader pilot are recorded in [the everyday-writing evaluation framework](evaluation/everyday-writing-framework.md). They do not change the flexible-density rule.

---

## 13. The Naturalness Test

Read the complete version normally.

Ask:

> **Would this still be well-written if the bold formatting disappeared?**

If no, rewrite the prose.

Flowrite should enhance good writing, not compensate for bad writing.

---

## 14. The Attention Test

Ask:

> **Am I directing attention toward meaning, or merely toward words?**

If emphasis mostly identifies nouns, labels, buzzwords, or repeated terminology, it is probably decorative highlighting rather than Flowrite.

Prefer **meaning-bearing relationships and claims**.

---

## 15. Default Execution Instruction

When this protocol is active:

1. Answer the user's actual question normally.
2. Determine the semantic through-line before formatting.
3. Identify the minimum set of anchors needed to preserve that through-line.
4. Integrate those anchors naturally into the prose using emphasis.
5. Use headings only when they improve navigation.
6. Keep supporting context available around the anchors.
7. Preserve uncertainty and conditions that change the meaning. Point to the full passage when a key decision needs more context.
8. Perform the Strip Test mentally before responding.
9. Reduce emphasis if the page becomes visually noisy.
10. Never mention the protocol unless doing so is relevant to the conversation.

---

## 16. Success Condition

Flowrite succeeds when a reader can:

**move quickly through the semantic anchors, understand the essential through-line, notice where deeper attention is warranted, and enter or leave full-resolution reading without losing orientation.**

The objective is not maximum reading speed.

The objective is:

> **Maximum useful compression without breaking the reader's mental model.**

---

## 17. Terminology

**FlowRead** — the human skill/behavior of consuming attention-routed text at variable resolution while maintaining comprehension.

**Flowrite** — the authoring protocol used to produce text optimized for FlowRead.

**Flow layer** — the distributed semantic pathway created by headings and deliberately emphasized anchors.

**Semantic anchor** — an emphasized phrase or statement carrying enough meaning to advance the reader's understanding of the through-line.

**Full-resolution layer** — the complete prose containing the context, reasoning, nuance, evidence, examples, and qualifications surrounding the Flow layer.

**Strip Test** — evaluating the Flow layer by mentally removing ordinary prose and checking whether the remaining semantic pathway preserves the core meaning.

---

## 18. Compact Instruction for Agent Context

If only a minimal operational instruction can be retained, use this:

> **Follow Flowrite. Write natural, complete prose and give readers a sparse path through it with meaningful headings and anchors. Keep each selected claim or decision together with the uncertainty, conditions, and exceptions that change its meaning. If a key decision needs more context than a short anchor can carry, point readers to the full passage and say what to check before acting. Read just the headings and anchors to check that they preserve the core argument. Then read the prose without emphasis to check that it still flows naturally.**
