# TakeMeter — Planning Document
### AI201 · Project 3

---

## 1. Community

**Community:** r/soccer (reddit.com/r/soccer)

I chose r/soccer because I follow soccer and am familiar with how the community discusses the game. This means I can judge annotation quality from experience — I know what counts as genuine tactical reasoning versus a bold claim dressed up to sound analytical.

r/soccer is a strong fit for a classification task for two reasons. First, the discourse is genuinely varied in quality: a single match thread might contain a tweet-length emotional reaction, a multi-paragraph tactical breakdown, and a confident player ranking with no supporting argument — all within the same 100 comments. Second, the distinctions between these post types are real and recognized by the community itself. Regular members complain about "hot takes," ask for "actual analysis," and react with "this" to pure emotional posts. The labels map onto patterns that already exist in how the community talks about itself.

---

## 2. Label Taxonomy

### `analysis`
A post that makes a structured argument using specific evidence: statistics, tactical observations, historical comparisons, or concrete match examples. The reasoning would hold up even if you stripped the opinion framing — the evidence is doing real work, not just decorating an assertion.

**Example 1:**
> "City's press is broken this season. Their PPDA has dropped from 8.1 to 12.7 — they're not winning the ball high anymore. When Rodri was there, they triggered press with his positioning. Without him, the midfield has no anchor and the wingers are pressing out of shape."

**Example 2:**
> "People forget that Bellingham is only 20 and already averaging 0.67 goal contributions per 90 in La Liga, which puts him ahead of where Zidane and Laudrup were at the same age in the same league. The ceiling comparisons are actually justified."

---

### `hot_take`
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues — often comparative ("X is better than Y"), predictive, or evaluative ("X is overrated/underrated"). May cite one stat, but the stat is decorative rather than the basis of the argument.

**Example 1:**
> "Mbappe is already the best player in the world and it's not even close. Anyone saying otherwise is just a Messi/Ronaldo era nostalgia merchant."

**Example 2:**
> "Arteta will never win the Champions League. He doesn't have the mentality for knockout football — you could see it in every big away game last season. Arsenal are a domestic project, not a European one."

---

### `reaction`
An immediate emotional response to a specific, recent event: a goal, match result, red card, injury, or transfer announcement. The post only makes sense in context of what just happened. Short, feeling-first, with little or no argument. The post would be meaningless if you removed the triggering event.

**Example 1:**
> "THAT RED CARD CHANGED EVERYTHING. Absolutely robbery. I'm done."

**Example 2:**
> "He's actually gone. 11 years. Thank you for everything, Leo. This doesn't feel real."

---

## 3. Hard Edge Cases

### Edge Case 1: The stat-laden hot take
The most common ambiguity in r/soccer: a post that cites one or two statistics but draws a broad, assertive conclusion that the stats don't actually support.

> "Mbappe's 22 goals in 18 games this season prove he's the best player alive, it's not even close."

This looks like `analysis` because it has a number, but the stat is cherry-picked to support a pre-formed conclusion. The argument wouldn't change if the stat were removed.

**Decision rule:** If removing the evidence would leave a complete, unchanged opinion, label it `hot_take`. Evidence that is decorative or cherry-picked does not make something `analysis`.

---

### Edge Case 2: The reasoned reaction
A longer post written immediately after a result that contains tactical observations but is still fundamentally about expressing feeling.

> "That second-half collapse was inevitable — we had no press trigger and their wingers had acres of space. Typical Arteta, no adjustments off the bench. Absolutely fuming."

This has tactical language but the primary purpose is venting about an outcome.

**Decision rule:** If the post's primary purpose is expressing a feeling about an outcome (even with tactical color), label it `reaction`. If the primary purpose is building an argument that stands independently of the result, label it `analysis`.

**Sub-rule (from stress-test):** A structured causal argument (X causes Y because Z) counts as `analysis` even without statistics, as long as the logic is falsifiable and not just an assertion. Tactical vocabulary alone ("the gaps were embarrassing," "no answers against a 4-4-2") without causal structure stays `reaction`.

---

### Edge Case 3: The calm transfer opinion
A measured, non-emotional opinion about a transfer or tactical decision that contains no evidence.

> "I think signing another midfielder this window would be a mistake — we need a striker more urgently."

Not emotional enough for `reaction`, not evidenced enough for `analysis`.

**Decision rule:** Opinions stated without supporting reasoning are `hot_take` regardless of tone. The label captures argument structure, not emotional intensity.

---

### Edge Case 4: The recurring-pattern claim triggered by a result
A post written after a loss that makes a claim extending well beyond the specific match.

> "After watching that performance, I'm convinced this squad has a mentality problem. They fold every time a big game comes. Been saying it for two years."

Triggered by a result and emotionally framed, but the main claim ("mentality problem," "every big game") is a general verdict that pre-dates the event.

**Decision rule (from stress-test):** If the main claim is a recurring pattern or general verdict that pre-dates the triggering event, label it `hot_take`. If the claim is specific to what just happened, label it `reaction`.

---

## 4. Data Collection Plan

**Source:** old.reddit.com/r/soccer — manually browse and copy-paste posts and comments using browser scraping (no API required). Sources within the subreddit:

| Label | Primary sources |
|---|---|
| `analysis` | Weekly "Analysis/Tactics" megathreads, top-level comments in tactical discussion posts, "Why X will/won't win" threads |
| `hot_take` | "Controversial opinion" threads, player ranking debates, top-level comments in transfer gossip posts |
| `reaction` | Live match threads (pinned during matches), transfer confirmation posts, injury news threads |

**Target:** 70 examples per label (210 total), collected before labeling begins. Read 30–40 first before committing to annotate, to verify labels apply cleanly to real posts.

**If a label is underrepresented after 200 examples:** Actively seek posts from underrepresented thread types (e.g., if `reaction` is low, go to archived match threads). Do not create synthetic examples or duplicate posts.

**CSV format:** `text`, `label`, `source_url`, `pre_labeled` (boolean — tracks which examples were initially labeled by the LLM assistant).

---

## 5. Evaluation Metrics

**Metrics used:**
- **Overall accuracy** — required by the project; useful for a high-level comparison between fine-tuned model and baseline
- **Per-class F1 score** — necessary because accuracy can be misleadingly high if one label dominates. With 3 labels, a model that always predicts `hot_take` could achieve ~33% accuracy while appearing functional. F1 per class reveals if the model has learned to distinguish all three labels or is just predicting the majority class
- **Confusion matrix** — shows which label pairs are being confused. The `analysis`/`hot_take` boundary is the hardest to learn; if the model is systematically confusing these two, the matrix will show it clearly and motivate the error analysis
- **Macro-averaged F1** — averages F1 across all classes without weighting by support, so a weak per-class score can't be hidden by a strong majority class

Accuracy alone is insufficient because the task is 3-class and the labels are not perfectly balanced. A model that never predicts `reaction` (a harder label with less training data) can still post decent accuracy. F1 per class catches this.

---

## 6. Definition of Success

A classifier is **genuinely useful** for a community moderation or discourse-quality tool if it meets all three of these criteria:

1. **Overall accuracy ≥ 75%** on the test set — at this level the model is right 3 out of 4 times, which is meaningful signal for a 3-class subjective task on 200 examples
2. **Per-class F1 ≥ 0.65 on every label** — ensures the model hasn't given up on a hard class. If any single label is below this, it's not reliably distinguishing that category
3. **Beats the Groq zero-shot baseline by ≥ 10 percentage points** — demonstrates that fine-tuning on community-specific annotated data actually added value over a general-purpose LLM with a prompt

**"Good enough for deployment"** means all three criteria are met and the confusion matrix shows no single error pattern that would undermine trust (e.g., systematically miscalling `reaction` as `analysis` would make the tool useless for quality filtering).

If the fine-tuned model doesn't beat baseline by ≥10 points, the evaluation report will focus on why — likely label ambiguity or insufficient training data — rather than claiming success.

---

## 7. AI Tool Plan

### Label stress-testing
Before annotating, give Claude the three label definitions and ask it to generate 10 posts that sit at the boundary between two labels — especially `analysis`/`hot_take` and `reaction`/`hot_take`. If any generated post can't be cleanly assigned, tighten the definition and decision rule before starting annotation. This step happens *before* collecting the 200 examples.

### Annotation assistance
Claude will pre-label a batch of examples (labeling all 200+ posts with the system prompt from Section 5 of the notebook). I will review every pre-labeled example and correct any I disagree with. Disagreements are treated as annotation signal — they reveal which posts are genuinely ambiguous and may require a decision rule update. All pre-labeled examples will be tracked with a `pre_labeled = True` flag in the CSV and disclosed in the AI usage section of the README.

### Failure analysis
After running the fine-tuned model on the test set, I will export the list of wrong predictions (text + true label + predicted label) and give them to Claude with the prompt: "Identify any systematic pattern in these errors — are there types of posts the model consistently misclassifies?" I will then verify the claimed pattern by re-reading the examples myself. Patterns identified only by the AI without verification won't be included in the evaluation report.

---

## 8. Stretch Features (to update before starting)

- [ ] Inter-annotator reliability (Cohen's kappa with a second labeler on 30+ examples)
- [ ] Confidence calibration analysis
- [ ] Error pattern analysis (systematic, not just per-example)
- [ ] Deployed web interface
