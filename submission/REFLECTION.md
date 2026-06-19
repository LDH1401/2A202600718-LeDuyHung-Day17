# Reflection — Day 17 (≤ 200 words)

Answer briefly, in your own words. This is graded on reasoning, not length.

1. **The flywheel.** Day 13 emitted agent traces; today you turned them into an
   eval set and DPO pairs that Day 22 will train on. Which step in
   `traces → Bronze → datasets` would break most silently in production if you
   got it wrong — and how would you detect it?

2. **Decontamination.** Your run dropped 2 of 3 preference pairs because their
   prompts were in the eval set. What concretely goes wrong if you *skip* this
   step and train on those pairs? How would the lie show up in your metrics?

3. **Point-in-time.** The naive join leaked a future `lifetime_spend` into the
   training row. Describe one feature in a system you know that would be
   dangerous to join without an `ASOF`/point-in-time guard.

4. **Graph vs vector.** From `kg_demo.py`, name one question the knowledge graph
   answers well that flat chunk retrieval (`embed.py`) would struggle with, and
   one where the graph is overkill.

_Write your answers below._

1. The most silent failure would be losing or mislabeling root-span fields when
   flattening traces into Bronze, especially `input`, `output`, `status`, and
   `split`. The pipeline would still run, but eval/DPO datasets would be wrong.
   I would detect it with span-count checks, null-rate checks, split distribution
   checks, and sampled trace-to-dataset lineage review.

2. If decontamination is skipped, the model can train on the same prompts used
   for grading. The eval score then becomes inflated because the model memorizes
   expected answers instead of generalizing. The lie would show up as excellent
   offline eval but weaker performance on fresh production prompts.

3. A dangerous feature is a user's lifetime spend or fraud count. If a training
   row for June 1 joins a value computed on June 4, the model sees information
   that would not exist at prediction time. It needs an ASOF/point-in-time guard.

4. The knowledge graph answers "Where does a widget ship from?" well because it
   can traverse `widget -> accessory -> Hanoi fulfillment center`. Flat vector
   retrieval struggles because no single chunk contains the full chain. For a
   direct lookup like "What is the widget return window?", vector retrieval is
   enough and the graph is overkill.
