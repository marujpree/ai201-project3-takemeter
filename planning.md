# TakeMeter Planning Document
### AI201 · Project 3

## 1. Community

**Community:** r/soccer (reddit.com/r/soccer)

I chose r/soccer because I follow soccer and know how people talk there. That means I can actually tell whether a label makes sense based on experience. I know what real tactical reasoning looks like versus someone just stating an opinion with no support.

r/soccer works well for this kind of classification task for two reasons. First, the types of posts vary a lot. A single match thread can have pure emotional reactions, detailed tactical breakdowns, and player rankings with no backing argument all in the same place. Second, these differences are things the community already notices on its own. Regular members call out "hot takes," ask for "actual analysis," and reply with "this" to short emotional posts. The labels I picked map onto patterns the community itself already talks about.

---

## 2. Label Taxonomy

### `analysis`
A post that makes a real argument using specific evidence like stats, tactical observations, historical comparisons, or concrete match examples. The reasoning holds up even if you strip out the opinion framing. The evidence is doing real work, not just making an assertion look smarter.

**Example 1:**
> "City's press is broken this season. Their PPDA has dropped from 8.1 to 12.7 and they're not winning the ball high anymore. When Rodri was there, they triggered press with his positioning. Without him, the midfield has no anchor and the wingers are pressing out of shape."

**Example 2:**
> "People forget that Bellingham is only 20 and already averaging 0.67 goal contributions per 90 in La Liga, which puts him ahead of where Zidane and Laudrup were at the same age in the same league. The ceiling comparisons are actually justified."

---

### `hot_take`
A bold, confident opinion with no real supporting evidence. The post asserts rather than argues. Usually comparative ("X is better than Y"), predictive, or evaluative ("X is overrated"). It might cite one stat but that stat is just decoration, not what the argument is actually based on.

**Example 1:**
> "Mbappe is already the best player in the world and it's not even close. Anyone saying otherwise is just a Messi/Ronaldo era nostalgia merchant."

**Example 2:**
> "Arteta will never win the Champions League. He doesn't have the mentality for knockout football, you could see it in every big away game last season. Arsenal are a domestic project, not a European one."

---

### `reaction`
A direct emotional response to a specific recent event like a goal, result, red card, injury, or transfer. The post only makes sense because of what just happened. Usually short and feeling first, with little or no argument. If you removed the triggering event the post would be meaningless.

**Example 1:**
> "THAT RED CARD CHANGED EVERYTHING. Absolutely robbery. I'm done."

**Example 2:**
> "He's actually gone. 11 years. Thank you for everything, Leo. This doesn't feel real."

---

## 3. Hard Edge Cases

### Edge Case 1: The stat-laden hot take
The most common tricky case in r/soccer: a post that cites one or two stats but draws a broad, assertive conclusion that the stats do not actually support.

> "Mbappe's 22 goals in 18 games this season prove he's the best player alive, it's not even close."

This looks like `analysis` because it has a number, but the stat is cherry picked to support a conclusion that was already formed. The argument would be the same without the stat.

**Decision rule:** If removing the evidence leaves the opinion completely intact, label it `hot_take`. Decorative or cherry picked evidence does not make something `analysis`.

---

### Edge Case 2: The reasoned reaction
A longer post written right after a result that uses tactical language but is really just about expressing frustration.

> "That second half collapse was inevitable, we had no press trigger and their wingers had acres of space. Typical Arteta, no adjustments off the bench. Absolutely fuming."

This has tactical language but the main point is venting about the outcome.

**Decision rule:** If the post is mainly expressing a feeling about what just happened (even with some tactical color), label it `reaction`. If the main point is building an argument that stands on its own regardless of the result, label it `analysis`.

**Sub rule (from stress test):** A structured causal argument (X causes Y because Z) counts as `analysis` even without stats, as long as the logic is falsifiable and not just an assertion. Tactical words alone ("the gaps were embarrassing," "no answers against a 4-4-2") without any causal structure stays `reaction`.

---

### Edge Case 3: The calm transfer opinion
A calm, non-emotional opinion about a transfer or tactical decision with no evidence.

> "I think signing another midfielder this window would be a mistake, we need a striker more urgently."

Not emotional enough for `reaction`, not evidenced enough for `analysis`.

**Decision rule:** Opinions with no supporting reasoning are `hot_take` regardless of tone. The label is about argument structure, not emotional intensity.

---

### Edge Case 4: The recurring pattern claim triggered by a result
A post written after a loss that makes a claim going well beyond the specific match.

> "After watching that performance, I'm convinced this squad has a mentality problem. They fold every time a big game comes. Been saying it for two years."

Triggered by a result and emotionally framed, but the main claim ("mentality problem," "every big game") is a general verdict that predates the event.

**Decision rule (from stress test):** If the main claim is a recurring pattern or general verdict that predates the triggering event, label it `hot_take`. If the claim is specific to what just happened, label it `reaction`.

---

## 4. Data Collection Plan

**Source:** YouTube comments collected manually by browsing soccer focused videos. Reddit's public JSON API was attempted first but returns 403 for all unauthenticated requests as of 2025. YouTube comments from soccer focused videos give the same variety of discourse.

| Label | Primary YouTube sources |
|---|---|
| `analysis` | Comments on tactical breakdown videos (JJ Bull "5 Football Trends That Will Define 2024/25", tactical breakdown of Tuchel's 3-4-3 vs Pep's Man City in the 2021 Champions League Final) |
| `hot_take` | Comments on player ranking/debate videos (SDS "Top 50 Footballers of All Time" podcast) |
| `reaction` | Comments on match highlight videos (England vs Ghana 2022 World Cup highlights) |

**Actual collection:** 240 examples collected manually by opening each video, scrolling through the comments, and picking comments that clearly fit one of the three label types. Roughly 80 comments per label type were selected across the four videos during a May to June 2026 window. Comments were then pre labeled by Claude using the planning.md decision rules and reviewed and corrected manually.

**If a label is underrepresented after 200 examples:** Manually browse more YouTube videos of the same type and pick more examples. Do not create fake examples or duplicate posts.

**CSV format:** `text`, `label`, `source_type`, `source_url`, `pre_labeled` (boolean that tracks which examples were initially labeled by Claude).

---

## 5. Evaluation Metrics

**Metrics used:**
- **Overall accuracy** required by the project; useful for a basic comparison between the fine tuned model and baseline
- **Per-class F1 score** needed because accuracy can look fine even if one label dominates. With 3 labels, a model that always predicts `hot_take` would get around 33% accuracy and seem okay. F1 per class shows whether the model has learned all three labels or is just picking the easy one
- **Confusion matrix** shows which labels are being mixed up. The `analysis`/`hot_take` boundary is the hardest; if the model keeps confusing these two the matrix will make that obvious
- **Macro-averaged F1** averages F1 across all classes without weighting by how many examples each has, so a weak class cannot be hidden by strong performance on a bigger class

Accuracy alone is not enough because this is a 3 class task and the labels are not perfectly balanced. A model that never predicts `reaction` can still post decent accuracy. F1 per class catches that.

---

## 6. Definition of Success

A classifier is **actually useful** for a community moderation or discourse quality tool if it meets all three of these:

1. **Overall accuracy >= 75%** on the test set. At this level the model is right 3 out of 4 times, which is real signal for a 3 class subjective task on 200 examples
2. **Per-class F1 >= 0.65 on every label.** This makes sure the model has not given up on a hard class. If any single label is below this it is not really distinguishing that category
3. **Beats the Groq zero-shot baseline by >= 10 percentage points.** This shows that fine tuning on community specific data actually added value over just using a general LLM with a prompt

"Good enough to use" means all three criteria are met and the confusion matrix shows no single error pattern that would make the tool useless (for example, always calling `reaction` as `analysis` would break it for quality filtering).

If the fine tuned model does not beat baseline by >=10 points, the evaluation report will focus on why, likely label ambiguity or not enough training data, rather than claiming success.

---

## 7. AI Tool Plan

### Label stress testing
Before annotating, give Claude the three label definitions and ask it to generate 10 posts that sit at the boundary between two labels, especially `analysis`/`hot_take` and `reaction`/`hot_take`. If any generated post cannot be cleanly assigned, tighten the definition and decision rule before starting annotation. This step happens before collecting the 200 examples.

### Annotation assistance
Claude will pre label a batch of examples using the system prompt from Section 5 of the notebook. I will review every pre labeled example and correct any I disagree with. Disagreements are useful because they show which posts are hard to label and may need a decision rule update. All pre labeled examples will be tracked with a `pre_labeled = True` flag in the CSV and mentioned in the AI usage section of the README.

### Failure analysis
After running the fine tuned model on the test set, I will export the list of wrong predictions (text + true label + predicted label) and give them to Claude with the prompt: "Identify any pattern in these errors, are there types of posts the model keeps misclassifying?" I will then verify the pattern by re reading the examples myself. Patterns that only the AI identified without me verifying will not go in the evaluation report.

---

## 8. Stretch Features (to update before starting)

- [ ] Inter-annotator reliability (Cohen's kappa with a second labeler on 30+ examples)
- [ ] Confidence calibration analysis
- [ ] Error pattern analysis (not just per example)
- [ ] Deployed web interface
