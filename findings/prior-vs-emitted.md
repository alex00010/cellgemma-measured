# For the direction of one gene, reading the file is as good as running the model

> ## ⚠ CORRECTION, 6 DEC, SHORTLY AFTER WRITING IT
>
> **The 8-point gap is largely an artefact of the prompt.** The 112 4-bit runs it was measured on
> were generated **without the turn wrapper** the model card explicitly requires
> (`<bos><|turn>user\n{prompt}<turn|>\n<|turn>model\n`): they sent the bare text.
>
> Repeating the same test with the 40 k562 runs of the identity study, which **do** carry it
> (`findings/sign-with-the-wrapper.txt`):
>
> | runs | emitted vs real | prior vs real | where they disagree |
> |---|---|---|---|
> | 4-bit, **without** wrapper (threshold 10) | 71.0 % | **79.0 %** | prior wins 81–44, **p = 0.0012** |
> | bf16, **with** wrapper (threshold 10) | **86.4 %** | 88.0 % | 31–22, **p = 0.27 (not significant)** |
> | bf16, with wrapper (threshold 5) | **87.8 %** | 88.6 % | 47–39, p = 0.45 |
>
> **With a properly formed prompt the model matches its prior**: the difference comes down to 0.8–1.6
> points and stops being significant. What still stands is that **it does not improve on it**:
> switching the model on adds no direction over what the file already has written down. What
> **falls** is the headline below, "reading the file beats the model".
>
> (Caveat: the two batches also differ in quantisation, 4-bit against bf16. The two causes are not
> separated. What is certain is that the 4-bit batch was badly invoked.)

> ### Second correction, 6 Dec: the degeneracy filter was wrong too
>
> This finding was measured discarding runs with `alternation >= 0.95`. That criterion is wrong
> (alternating +gene −gene **is** the model's normal output; degenerate means **repeating** genes),
> and here it threw away 16 of the 112 runs. With the right criterion, now in the scripts
> (`control_discordant_v2.usable`, measured in `degeneracy_filter.py` and
> `findings/sign-no-alternation-filter.txt`):
>
> | filter | runs | genes | emitted | prior |
> |---|---|---|---|---|
> | old (alternation) | 96 | 466 | 71.0 % | 79.0 % |
> | right one (repeats genes) | 112 | 1,680 | 69.2 % | 76.0 % |
> | none | 112 | 1,680 | 69.2 % | 76.0 % |
>
> The gap is still there in this batch (−6.8 pt), so the filter was **not** the cause. But with the
> genes properly measured **the escape route this finding declared closed opens up**: with the right
> filter there are enough genes to measure high thresholds, and there the gap disappears (threshold
> 30: emitted 83.8 % against prior 80.3 %, **+3.5 pt in the model's favour**; threshold 40: tied at
> 86.2 %). The "could it be sampling noise?" table below, made with the old filter, does not hold:
> the gap **does** close when more runs per gene are required.
>
> Summary of both corrections: what survives from this finding is that **switching the model on adds
> no direction over the file**. What does not survive is that it makes it worse.

> **Independent control, 6 Dec:** the Norman vector this finding uses passes the target-gene
> test in the activation direction (CRISPRa): 355 of 361 targets go up and their median percentile is
> 0.999 against 0.544 for a random gene (p = 2.9e-93). See `findings/control-activation-target.md`.

**6 Dec 2026.** Script `prior_vs_real.py`, full output in
`findings/prior-vs-emitted-output.txt`. No GPU needed: it uses the 112 runs already generated
(`results/k562_v2_112`), the real K562 vector we built from Norman 2019
(`results/mean_delta_global_norman_ours.json`, validated at rho = +0.935 against Google's `norman`
decoder) and the `mean_delta_global` of the `k562` decoder that ships inside the model.

## Where the question comes from

Half an hour earlier we measured that **the sign the model emits is right 70.6 % of the time**
against real K562 data, against 55.5 % by chance (p = 1.5e-11;
`findings/emitted-sign-vs-real.md`). That number is correct and is easy to report as a success. What
was missing is the comparison that puts it in its place: **the model carries inside it, in a JSON
file 2,699 parameters away, a vector with each gene's mean direction in K562**. If all we want is
the direction, that file can be read without switching the model on. Which of the two is more
accurate?

## The result

Over the **466 genes** named in at least 10 of the 112 runs and present in all three vectors:

| | agreement with real K562 | its own null | advantage over the null |
|---|---|---|---|
| what the model **emits** | 71.0 % | 55.9 % | **+15.1 pt** |
| its **prior** k562, without running the model | **79.0 %** | 58.5 % | **+20.5 pt** |

(The two nulls differ because each vector's proportions of + and − are not the same; that is why the
column to look at is the right-hand one, and why the decisive contrast is the head-to-head below,
which depends on no null.)

**Generating text with the model degrades the information it already had written down.** That is 8
points of agreement, or 5.4 points of advantage over the null, lost on the way through stage 1.

## Trying to break it: could it just be that `emitted` is estimated from few runs?

It is the obvious escape route and it was written in the docstring before running it: the prior is
exact and the emitted sign is estimated from a few runs per gene, so part of the gap could be
sampling noise. **If that were it, the gap would have to close when more runs per gene are
required.** It does not:

| genes named in >= N runs | genes | emitted | prior | difference |
|---|---|---|---|---|
| 5 | 978 | 67.6 % | 79.7 % | **−12.1 pt** |
| 10 | 466 | 71.0 % | 79.0 % | **−7.9 pt** |
| 20 | 143 | 67.8 % | 79.7 % | **−11.9 pt** |
| 30 | 28 | — | — | not measured (fewer than 30 genes) |

The gap stays between 8 and 12 points and shows no tendency to close. At 30 runs or more only 28
genes are left and the test has no resolution, so nothing is claimed there.
*(Superseded by the second correction above: with the right degeneracy filter the gap does close.)*

## The contrast that depends on no null

Of the 466 genes, **in 125 what the model emits and its own prior say different things**. In those
125, reality is the direct arbiter, with no marginals or nulls to correct for:

- **the prior wins: 81 of 125 (64.8 %)**
- the emitted sign wins: 44 of 125 (35.2 %)
- two-sided sign test **p = 0.0012**

When the model departs from its file, it is wrong twice for every time it is right.

## What can and cannot be said

**Can be said:** for the task "does this gene go up or down, on average, when K562 is perturbed?",
switching CellGemma on is no better than reading the `mean_delta_global` of the k562 decoder that
ships in the model's repository. *(In this badly invoked batch it was 8 points worse; with a
properly formed prompt the difference is 1.6 points and not significant — see the correction at the
top.)*

**Cannot be said** that the model is useless. This measurement is about the **mean sign per gene**,
which is precisely the quantity the prior estimates well by construction. What the prior cannot do
and the model can is **choose which genes to name for a specific compound**: there the prior is a
constant identical for every compound, and the repository's one positive
(`findings/discordant-genes-result.md`) lives precisely in that choice. Both fit together: stage 1
contributes in the selection and takes away in the direction.

**And it fits what was measured earlier:** the emitted sign agrees with its prior 73.2 % of the time
(p = 4.1e-17) and, in the genes where prior and reality disagree, the model follows the prior
(`findings/emitted-sign-vs-real.md`). Today's adds the missing step: it does not only follow the
prior, *in this batch* it follows it badly.

## Reproduce

    .venv/Scripts/python.exe -I scripts/prior_vs_real.py

Needs `results/k562_v2_112/`, `results/mean_delta_global_norman_ours.json` (generated by
`validate_pipeline_norman.py`) and `model/decoders/k562/mean_delta_global.json`.
