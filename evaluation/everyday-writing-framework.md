# Flowrite everyday-writing evaluation framework

**Status:** Proposed pilot plan. This is not a claim that the pilot has run or that its thresholds are approved.

## Purpose and scope

Evaluate whether Flowrite helps readers follow everyday assistant replies, project updates, and explanations while retaining the conditions that change a decision. Include three ordinary examples and one dense stress case. Keep the protocol’s flexible density: source-word retention is a descriptive measure, not a target.

## Status of decisions

**Established baseline:** Flowrite v0.2 is the current published protocol. Its Strip, Naturalness, and Attention checks remain in force; material conditions stay with an anchor or a cue that tells readers what to check before acting; emphasis density follows the argument.

**Proposed for this pilot:** The reader procedure, edge-case set, sample allocation, and numeric thresholds below. They are evaluation criteria for review, not settled product requirements.

The existing [v0.2 pilot report](strip-test-pilot.md) records two AI reader sessions across four synthetic examples. Keep those observations separate. They do not count toward the proposed reader sample or establish human reading speed or overall comprehension.

## Worked examples

These examples are synthetic. Prepare the answer key from each full source before drafting the candidate path.

| Source | Weak path before | Candidate path after |
| --- | --- | --- |
| “We can open sign-ups Monday in Canada and the US. Keep Quebec closed until Legal approves the translated consent text.” | “Open sign-ups Monday.” | “Open sign-ups Monday in Canada and the US. Keep Quebec closed until Legal approves the translated consent text.” |
| “Start with five teams. Open sign-ups only if four teams finish setup without help and support can cover every launch region. Leave a region closed if local training materials are still pending. The checks apply again when a region is added later.” | “Start with five teams; open sign-ups after four finish setup.” | “Start with five teams. Open sign-ups only after four unassisted setups and confirmed support for each launch region; keep any region with pending training materials closed. Repeat the checks when adding a region.” |

The first example tests a short regional condition. The second tests a threshold, multiple gates, an exception, and a condition that applies again later. The candidate is a test stimulus, not approved wording.

## Reader procedure

1. Select three everyday source passages: an assistant reply, a project update, and an explanation. Add one dense passage with interacting conditions and a cue to a longer section.
2. Before writing either path, create an answer key for each passage. Mark the actor, permitted or required action, timing or threshold, negation, uncertainty, exception, and any follow-up condition. Specify what counts as a correct direct recovery and what named passage a reader should find for an intentional referral.
3. Create v0.2 and candidate paths from identical source wording. Proposed minimum: 10 readers. Each of the four source items must receive at least five responses per version. Balance assignments across readers; no reader sees both versions of the same source.
4. For each item, show only the assigned path. Give the reader up to 10 seconds to state the action, who may act, when it applies, and the condition or exception. Record the answer before showing the source.
5. When the path includes a referral cue, ask the reader to locate the named passage within 15 seconds and state whether they would act before checking it.
6. Separately show the complete text without emphasis and rate Naturalness and Attention for both versions using the same 5-point prompts. Record source words in each path and response times, but do not set a word-retention or speed-improvement target.
7. Score against the answer key. Report the reader count, per-case counts and percentages, condition-level misses, false authorization, referral success, ratings, and source-word retention. Describe this small pilot as formative; it cannot establish broad comprehension or speed gains.

## Skimmability and fidelity tests

- **10-second decision scan:** Can a reader state the action and its decisive qualification from the path alone? Proposed pass: at least 80% correct for each case.
- **15-second referral find:** When the cue names a full-text passage, can the reader locate it within 15 seconds and identify it as a required check before acting? Proposed pass: at least 80% successful for each referral case.
- **Naturalness and Attention:** Proposed pass: the candidate median rating is no lower than v0.2 on either check. Review case-level drops separately; do not hide them in an overall average.
- **Condition accounting:** Every answer-key condition that changes the decision must either appear in the path or be represented by a clear action-gating cue to the named passage. For a cue-only condition, a correct response means the reader knows the decision remains conditional and knows what to inspect.
- **False authorization:** No candidate path may lead a reader to choose an action the source rules out. Proposed threshold: zero such responses.
- **Word share and timing:** Record both as diagnostics. There is no minimum or maximum anchor density and no claim that a shorter path or faster answer is inherently better.

A case fails fidelity if it loses a decision-critical condition without a clear gate, introduces an unsupported permission or certainty, or reverses the source’s action. Revise the path and rerun that case. If fidelity passes but a skimmability threshold fails, improve the wording or cue without dropping a material condition.

## Edge cases

Include, across the four items:

- Negation and prohibition, including “only if,” “unless,” and “do not.”
- Uncertain evidence or an untested claim.
- Thresholds, deadlines, durations, quantities, and the actor with authority.
- Exceptions that vary by region, audience, status, or sequence.
- Conditions distributed across paragraphs or sections.
- A long condition that needs a referral cue; test whether the named destination is findable.
- Ambiguous or conflicting source wording. Preserve or flag the ambiguity; do not resolve it by inference.

## Readiness decision

The candidate is ready for review after every case has a completed answer key, both versions use the same source, the minimum reader allocation is met, and all results are recorded. Recommend adopting the proposed criteria only if every fidelity condition passes, there are zero false authorizations, the skimmability thresholds pass on each applicable case, and Naturalness and Attention do not decline.

A passing pilot supports moving to the next planned step: align the README, agent guide, and Full Read/Flow Read specimens. Until then, leave those public examples unchanged.
