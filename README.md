# Business Idea Trial

A Claude skill that puts a business idea on trial. It grades the evidence, runs the math, argues both sides, polls a 12-seat jury, and ends with a ruling: **Go**, **Fix first** or **Drop**.

## What you get

- **Evidence table:** each key claim is graded proven, supported, claimed or assumed
- **Math:** break-even, payback and lowest cash point, in low, base and high cases
- **Arguments:** prosecution, defense and cross-examination
- **Jury:** 12 viewpoints, including a customer, competitor, lender and accountant
- **Ruling:** the main reason, a confidence level, the cheapest useful next test, and a stop rule

## Install

### Claude Code (Mac or Linux)

```
git clone https://github.com/DavidWisniewski001/Idea-Court.git
mkdir -p ~/.claude/skills
cp -r Idea-Court/business-idea-trial ~/.claude/skills/
```

To use it in one project only, copy the folder into that project's `.claude/skills/` instead.

### Claude app

Zip the `business-idea-trial` folder and upload it as a skill in the app's skill settings.

## Use

In Claude Code, type `/business-idea-trial` followed by your idea. You can also just ask:

> Put this idea on trial: a mobile bike repair service for office parks, $90 per tune-up, $15,000 to start.

| Mode | Ask for | What it does |
| --- | --- | --- |
| Full trial | "Put this on trial" | Every step (the default) |
| Quick hearing | "Give me a quick hearing" | Main arguments, math and ruling, with no jury |
| Retrial | "Retry it with these changes" | Re-argues only what changed |

Prices, costs and any sales so far make the ruling more useful. Missing numbers are labeled as assumptions.

## Limits

- One model usually plays every juror, so the votes are not independent. Where subagents are available, you can ask for independent jurors.
- The vote is not a probability of success or a substitute for market research.
- The output is not legal, tax or financial advice.

## Credit

The courtroom format was inspired by [Idea Court](https://pontushenriksson.com/idea-court) by Pontus Henriksson. This skill was written independently and is not affiliated with or endorsed by him.

## License

[MIT](LICENSE)
