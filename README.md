<p><a href="#install"><picture><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Would they buy without the ad? Two shelves of shopping bags. People who saw the ad bought five, people who did not bought four. The extra bag is pink."></picture></a></p>

# Incrementality testing: would they buy without the ad?

Ad platforms claim every sale that happens near an ad. This skill runs the test that shows which sales the ad really added, and stops you from calling a winner too early.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: Show the ad to one group and leave the other one alone. It checks that the two groups are comparable. It says how many sales the ad added, and how sure it is."></picture></p>

```bash
npx skills add Hiberius/incrementality-testing
```

Works with Claude Code, Claude Desktop, Codex, Cursor and any agent that reads a `SKILL.md`. Python 3.8 or later, no dependencies, no network calls, 48 tests, MIT.

## The same data, two legal answers

```bash
python3 scripts/lift.py lift --control 50120/1204 --treatment 49880/1330
```
```
absolute lift  +0.2642 pp
relative lift  +11.00%   95% CI [+2.89%, +19.11%]
p = 0.00787  significant
```

```bash
python3 scripts/lift.py msprt --control 50120/1204 --treatment 49880/1330
```
```
always-valid p        0.30631
decision              keep collecting
```

Both are correct. The first is what you may claim if you committed to that sample size in
advance and looked once. The second is what you may claim if you have been watching it
daily. **Choosing the first after seeing that it is smaller is the bias itself.**

Checking a fixed-horizon p-value every day and stopping the first time it dips under 0.05
pushes the real false positive rate to around 30%. That is the main reason A/B results do
not replicate.

The test suite proves the fix: twenty peeks under a true null, 200 simulated experiments,
false positive rate stays at 1%.

## What it does

| Command | What you get |
|---|---|
| `srm` | Chi-square check on the split, per-arm deltas, and a hard stop when it fires |
| `lift` | Absolute and relative lift with a confidence interval and a fixed-horizon p-value |
| `msprt` | Always-valid p-value from a mixture SPRT: peek as often as you like |
| `cuped` | Variance reduction from a pre-period covariate, with the effective sample multiplier |
| `mde` | Sample size per arm for a target lift, alpha and power |

All of it in the standard library: normal CDF and inverse CDF, regularised incomplete
gamma for the chi-square tail, no SciPy.

## How it works inside

<p><picture><source media="(max-width: 767px)" srcset=".github/how-phone.webp"><img src=".github/how.webp" width="100%" alt="Check the split, then read the p-value you are allowed to read: two arms, srm check, stop, stop rule?, fixed horizon, always valid, cuped, decision"></picture></p>

## Check the split before you read anything

```bash
python3 scripts/lift.py srm --arms "control=52000,treatment=48000"
```
```
SAMPLE RATIO MISMATCH. Stop. Do not read the lift.
The assignment, the logging or a filter is broken. A lift computed on a
broken split means nothing.
```

Threshold 0.001, not 0.05. A false alarm costs you an hour of checking, a missed one
costs you the whole test.

## Free power out of data you already have

```bash
python3 scripts/lift.py cuped templates/experiment.example.csv --pre-column pre_28d --post-column post
```
```
correlation pre/post       0.5340
variance reduction         28.5%
equivalent to a sample     1.40x larger
```

The covariate is measured before assignment, so the treatment cannot have touched it,
which is what keeps the adjustment unbiased.

## Not significant is not no effect

The confidence interval decides. If it excludes the effect you would act on, you have
learned it is not there. If it still contains it, the test is underpowered, not negative.
The point estimate alone never tells you which.

## When you cannot randomise users

Inside an ad platform you rarely control assignment, and "exposed versus unexposed" is not
an experiment: the platform chose the exposed group precisely because they were more
likely to convert. Geo holdout, audience holdout, ghost ads and switchback designs, with
their failure modes, are in the reference, along with:

```
incrementality factor = incremental conversions / platform-reported conversions
```

A factor of 0.4 means the platform claims two and a half times what the campaign caused.

## Install

One skill:

```bash
npx skills add Hiberius/incrementality-testing
```

Or all ten, from inside Claude Code:

```
/plugin marketplace add Hiberius/hiberius-skills
```

## Documentation

- [`SKILL.md`](SKILL.md): the skill itself, what the agent reads
- [`references/experiment-design.md`](references/experiment-design.md): unit of randomisation, deterministic assignment, power, duration, guardrails
- [`references/reading-results.md`](references/reading-results.md): SRM, which p-value is legal, CUPED, novelty and primacy, Simpson's paradox
- [`references/geo-and-holdout.md`](references/geo-and-holdout.md): geo holdout, audience holdout, ghost ads, switchback, incremental CPA

## Related skills

- **[cpa-profit-ops](https://github.com/Hiberius/cpa-profit-ops)**: the profit maths these decisions feed
- **[competitor-ad-intelligence](https://github.com/Hiberius/competitor-ad-intelligence)**: what to test next
- **[lead-delivery-reconciliation](https://github.com/Hiberius/lead-delivery-reconciliation)**: the outcome data your experiment should be measured on

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=incrementality-testing) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. We buy the ads and measure what they add.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=incrementality-testing)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Contributing

Issues and pull requests are welcome.

## License

MIT.
