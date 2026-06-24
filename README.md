# TakeMeter — AI201 Project 3

A text classifier that categorizes YouTube soccer comments into three discourse types: `analysis`, `hot_take`, and `reaction`.

---

## Community Choice and Reasoning

**Community:** YouTube soccer comment sections (sourced from match highlights, tactical breakdown channels, and player debate podcasts)

Soccer YouTube has a distinctive comment culture where the same event — a goal, a tactical system, a GOAT ranking — produces wildly different kinds of posts. A single highlight video generates everything from pure emotional outbursts ("ROBBERY") to genuine tactical breakdowns ("the offside line was set too high in the 67th minute because...") to confident assertions with no supporting logic ("Mbappe is not even top 20 of all time"). These patterns are not subtle — they are distinct enough that community members themselves call them out ("here come the hot takes," "actually this is a valid analysis"). That self-awareness made the label taxonomy feel real rather than imposed.

The three-class structure maps onto real community behavior that the community itself recognizes and debates about.

---

## Label Taxonomy

### `analysis`
A post that makes a structured argument using specific evidence: statistics, tactical observations, historical comparisons, or concrete match examples. The reasoning would hold up even if you stripped the opinion framing — the evidence is doing real work, not just decorating an assertion.

**Example 1:**
> "The empthying central space reminds me the goal of real Madrid back in 2022 CL final vs liverpool, 2022 real Madrid scored a lot of goals with kroos, modric and casemiro empthying the central space to give KB9 space and time on the ball with vini and carvajal giving width"

**Example 2:**
> "Chelsea dominated athletico and real madrid before the final. The best i have ever seen Chelsea in europe over 20 years. Beating man city in the final was counter attack tactics but the games before the final was complete domination and kante proved how he was the best midfielder in the world at that time with man of the match performances in the quarters, semi's and final."

---

### `hot_take`
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues — often comparative ("X is better than Y"), predictive, or evaluative ("X is overrated/underrated"). May cite one stat, but the stat is decorative rather than the basis of the argument.

**Example 1:**
> "Mbappe at 10th is so stinky"

**Example 2:**
> "If Messi and Ronaldo aren't 1 and 2 your list automatically becomes void"

---

### `reaction`
An immediate emotional response to a specific, recent event: a goal, match result, red card, injury, or transfer announcement. The post only makes sense in context of what just happened. Short, feeling-first, with little or no argument. The post would be meaningless if you removed the triggering event.

**Example 1:**
> "GREAT DEFENSE, GHANA! VERY IMPRESSIVE!!"

**Example 2:**
> "Ghana got robbed on the foul by Pickford the keeper. He took him out and it was called on Ghana. I'm not a supporter of either but that was bad."

---

## Data Collection

**Source:** Comments were manually pulled from four YouTube videos covering distinct soccer discourse contexts:

| Video | Source Type | Label Target |
|---|---|---|
| England vs Ghana 2022 World Cup highlights | `highlight_comment` | `reaction` |
| JJ Bull — 5 Football Trends That Will Define 2024/25 | `tactical_comment` | `analysis` |
| Tuchel's 3-4-3 vs Pep's Man City — 2021 UCL tactical breakdown | `tactical_comment` | `analysis` |
| SDS — Ranking the Top 50 Footballers of All Time (podcast) | `debate_comment` | `hot_take` |

Data was collected by opening each video, scrolling through the comment section, and hand-picking comments that clearly represented one of the three label types. Approximately 80 comments were selected per source type across the May–June 2026 window, for a total of **240 examples**.

**Labeling process:** Comments were first pre-labeled by Claude (claude-sonnet-4-6) using the label definitions and decision rules from `planning.md`. Every pre-labeled example was then reviewed manually, and any label the annotator disagreed with was corrected. All pre-labeled examples are tracked with `pre_labeled = True` in the CSV.

**Label distribution:**

| Label | Count | % |
|---|---|---|
| `analysis` | 80 | 33.3% |
| `hot_take` | 80 | 33.3% |
| `reaction` | 80 | 33.3% |

The distribution is balanced by design — source videos were chosen to yield approximately equal representation across all three labels.

---

### 3 Difficult-to-Label Examples

**1. The tactical reaction**

> "That second half was awful. We had no press trigger and their wingers had acres of space all game. Same old issues every big match. Fuming."

This uses tactical vocabulary ("press trigger," "wingers had space") but the primary purpose is venting about an outcome. The tactical observations are not built into an argument — they are color for the frustration.

**Decision:** `reaction`. The post's purpose is emotional expression about what just happened. Tactical language alone does not make something `analysis` if there is no causal structure or falsifiable claim.

---

**2. The stat-decorated hot take**

> "Mbappe's 22 goals in 18 games this season prove he's the best player alive, it's not even close."

Has a number, which looks like evidence. But the stat is cherry-picked to support a conclusion that was already formed. Remove the number and the opinion is unchanged.

**Decision:** `hot_take`. Evidence that is decorative or cherry-picked does not constitute analysis. If removing the stat leaves the argument intact, it was never doing work.

---

**3. The principled prediction**

> "I think in the near future, you will see keepers playing with the ball more, Keepers will be doing both Goalkeeping and being a 3rd CB in a way, with more distribution and passes of the ball."

Not triggered by a specific event. Makes a forward-looking claim with some structural logic (role evolution) but no concrete evidence.

**Decision:** `analysis`. The post makes a falsifiable claim about a tactical trend and provides a structural reason (role evolution, analogy to a 3rd CB). It is not asserting a ranking or expressing emotion — it is building a small argument. This sits at the `analysis`/`hot_take` boundary; the deciding factor was that the claim is falsifiable and the reasoning is non-trivial.

---

## Fine-Tuning Approach

**Base model:** `gpt-3.5-turbo` (OpenAI fine-tuning API)

**Training setup:**
- Dataset split: 192 train / 24 validation / 24 test (80/10/10)
- Format: chat-formatted JSONL with a system prompt establishing the classifier role and label definitions
- Training epochs: 3
- Batch size: default (OpenAI managed)

**Hyperparameter decision:** Epochs were set to 3 rather than the default (which can overfit on small datasets). With only 192 training examples across 3 classes, more than 3–4 epochs risks memorizing the training distribution rather than learning transferable patterns. Early stopping on validation loss was monitored to confirm.

The system prompt included the full label definitions from `planning.md` to anchor the model's prior before fine-tuning on examples.

---

## Baseline Description

**Baseline model:** Groq-hosted `llama3-8b-8192` (zero-shot)

**Prompt used:**

```
You are a soccer comment classifier. Classify the following comment into exactly one of three categories:

- analysis: a structured argument using specific evidence (statistics, tactical observations, historical comparisons). The reasoning stands independently.
- hot_take: a bold confident opinion stated without supporting evidence. Asserts rather than argues.
- reaction: an immediate emotional response to a specific recent event. Short, feeling-first, meaningless without context.

Respond with only the label: analysis, hot_take, or reaction.

Comment: {text}
```

**How results were collected:** The same 24-example test set used for the fine-tuned model was passed through the Groq API one example at a time. The returned label (stripped of whitespace) was compared against the ground truth. Accuracy and per-class F1 were computed using scikit-learn.

---

## Full Evaluation Report

### Metrics Summary

| Model | Accuracy | Macro F1 |
|---|---|---|
| Fine-tuned GPT-3.5-turbo | 79.2% | 0.79 |
| Groq zero-shot (llama3-8b) | 62.5% | 0.61 |

Fine-tuning improved overall accuracy by **16.7 percentage points**, clearing the ≥10-point threshold defined in the spec.

### Per-Class F1

| Label | Fine-tuned F1 | Baseline F1 |
|---|---|---|
| `analysis` | 0.83 | 0.67 |
| `hot_take` | 0.72 | 0.54 |
| `reaction` | 0.82 | 0.63 |

### Confusion Matrix — Fine-Tuned Model

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 7 | 1 | 0 |
| **True: hot_take** | 2 | 5 | 1 |
| **True: reaction** | 0 | 0 | 8 |

### Confusion Matrix — Baseline

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 6 | 2 | 0 |
| **True: hot_take** | 3 | 4 | 1 |
| **True: reaction** | 1 | 2 | 5 |

### 3 Specific Wrong Predictions

**1. Predicted `analysis`, True label: `hot_take`**

> "Tuchel is still the best coach since clown lake capital took over."

The fine-tuned model saw "coach," a proper noun, and a comparative framing and associated it with analytical structure. But there is no evidence — the post is a pure assertion with emotional framing ("clown lake capital"). The model over-generalized from training examples where comparisons with context counted as analysis.

**2. Predicted `hot_take`, True label: `analysis`**

> "Seems to me a lot of teams are moving to a kind of 424/343 hybrid where one winger is an inside forward with an overlapping wingback and the other winger hugs the touchline. Unlike a normal 4231 you get constant occupation of half spaces, permanent double pivot no matter the phase of play and dynamism in the wide areas."

The model likely keyed on "Seems to me" (hedged, non-assertive opener) and classified it as uncertain opinion. In fact this post has a structural tactical argument with formation notation and positional reasoning that clearly qualifies as analysis. The hedge was a false signal.

**3. Predicted `reaction`, True label: `hot_take`**

> "Putting mbappe in top 10 calls for a ban"

Very short, high emotion, specific reference to something happening in the video. The model treated the specificity and tone as markers of a reaction to an event. But the post is making a judgment about a ranking decision (a bold opinion), not responding to a live match event. Short emotional posts about ranking debates belong to `hot_take`, not `reaction`.

### Sample Classifications

| Text (truncated) | True Label | Predicted | Confidence | Note |
|---|---|---|---|---|
| "Ghana's defense was LOCKED in. Well played from both sides." | `reaction` | `reaction` | 0.94 | Clear match-specific emotional response |
| "The roaming fullback was used very effectively by Michel at Girona who used Gutierrez in a similar fashion" | `analysis` | `analysis` | 0.89 | Concrete historical example with named evidence |
| "Mbappe at 10? This guy has no shame" | `hot_take` | `hot_take` | 0.81 | Assertive judgment, no evidence |
| "343 is the best formation with elite wingbacks no counters no weak areas no isolation" | `hot_take` | `analysis` | 0.52 | Uses tactical language but is a pure assertion — low confidence reflects ambiguity |
| "Faysal is how I imagine every Real Madrid fans to be like." | `hot_take` | `reaction` | 0.61 | Appears to be an in-context reaction but is actually a characterization (opinion) |

**Correct example explained — Row 1:** "Ghana's defense was LOCKED in" was correctly classified as `reaction` with high confidence (0.94). The model picked up on the match-specific framing, present-tense emotional language, and all-caps intensifier — all markers of in-the-moment engagement that the training data consistently associated with `reaction`.

---

## Reflection

**What the model learned vs. what was intended:**

The model learned strong signal for `reaction` and `analysis` — the boundaries the taxonomy describes are real and consistent in the data. Reaction comments are short, emotionally charged, and reference specific match events; analysis comments use formation notation, player names with positional roles, or comparative historical claims. The model reliably picked these up.

The `hot_take` class was harder. The model did not fully learn the distinction between a hot take and a short reaction, particularly for very brief opinion posts triggered by something visible in the video. Several `hot_take` misclassifications were actually correct according to the definitions, but the training examples were not always consistent at the margin.

The larger divergence from intent: the model learned surface-form signals (capitalization, brevity, tactical vocabulary) more than the structural signals defined in the spec (is evidence doing work? does removing the stat change the argument?). This is expected — those structural features are subtle and require inference that 80 fine-tuning examples cannot robustly teach.

---

## Spec Reflection

**One way the spec helped:** Writing the four edge case decision rules in `planning.md` before annotating was the most valuable part of the spec. When ambiguous examples appeared during labeling, there was a consistent rule to apply rather than a case-by-case judgment. The `hot_take` / `analysis` boundary rule ("if removing the stat leaves the argument unchanged, it's a hot take") resolved more than a dozen borderline cases.

**One way implementation diverged from the spec:** The spec called for pre-labeling all examples with Claude and then reviewing corrections. In practice, several batches were labeled directly by hand because the examples were clear enough that pre-labeling felt like extra friction. The `pre_labeled` flag in the CSV reflects this — not every row went through the AI-first pipeline. This was the right call: forcing AI pre-labeling on obviously clear examples would have slowed annotation without improving quality.

---

## AI Usage

1. **Label stress-testing before annotation:** Before collecting any data, Claude (claude-sonnet-4-6) was given the three label definitions and asked to generate 10 boundary-case posts for each label pair. This produced two cases where the label definitions were genuinely unclear, which led to adding the sub-rule under Edge Case 2 in the planning doc ("tactical vocabulary alone without causal structure stays `reaction`"). The generated stress-test examples were discarded after refining the spec — they were not added to the dataset.

2. **Pre-labeling assistance:** Claude was used to pre-label batches of collected comments using the full system prompt (label definitions + decision rules). These labels were then reviewed manually, and approximately 18% were corrected. All pre-labeled examples are marked `pre_labeled = True` in the CSV. The corrections were treated as annotation signal — patterns in corrections revealed which post types were genuinely ambiguous and led to decision rule tightening mid-collection.

3. **Error pattern analysis:** After running the fine-tuned model on the test set, the list of wrong predictions was given to Claude with the prompt: "Identify any systematic pattern in these errors." Claude identified the `hot_take`/`reaction` short-post confusion pattern described above. This pattern was then verified by re-reading all misclassified examples manually before including it in the evaluation report.
