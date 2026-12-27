# VC deal pipeline

<a href="https://aradyaacovi.github.io/#p-dealflow"><img src="docs/cover.png" width="100%" alt="VC deal pipeline: from first intro to the investment committee"></a>

In a student venture fund, analysts guide startups from a first intro to the investment committee. Without a shared process, steps get skipped, startups go quiet, and the manager has to ask around to know where things stand. This tool gives every startup the same process.

<a href="https://aradyaacovi.github.io/#p-dealflow"><img src="docs/button-try.png" height="40" alt="Try it in the browser"></a>

The button opens a newer version of the idea, in Hebrew. The version in this repository is in English, and [runs on your computer](#run-it). Both use a fictional fund and made-up startups.

[![tests](https://github.com/aradyaacovi/vc-deal-pipeline/actions/workflows/test.yml/badge.svg)](https://github.com/aradyaacovi/vc-deal-pipeline/actions/workflows/test.yml)

## My part

I mentor startups in a university fund, and the product decisions come from that work. I designed the process, the evaluation rule and the roles. Claude Code wrote the code under my direction, and automated tests check it.

## What it does

**The analyst always knows the next step.** Each startup has one checklist in four phases, and steps that need writing come with a draft.

![A startup page with its checklist, next step and open questions](docs/screenshots/deal.png)

**The manager sees where startups get stuck.** Seven measures and four charts show how many startups reach each stage and how long it takes. Every number has a [written definition](docs/METRICS.md).

![Analytics: key measures and a chart of where startups drop out](docs/screenshots/analytics-top.png)

**Messy files are checked before they get in.** An import shows which rows were rejected, which were cleaned, and why.

![Import check: rejected rows, cleaned rows and a quality score](docs/screenshots/import-check.png)

## Three decisions I made

| Decision | Why |
|---|---|
| The tool suggests a traffic light, and the analyst decides | A count cannot replace judgment about a team, but a visible rule keeps evaluations consistent |
| What founders say is kept apart from what we verified | A claim should never be mistaken for a finding |
| The manager sees exceptions first | A red light, a quiet startup or a missing form needs attention. The rest can wait |

[All the decisions and their trade-offs](docs/DECISIONS.md)

## What it is not

This is a demo that runs in the browser. It has no server and no sign-in, so the roles show the idea and do not protect data. A real deployment would enforce them on the server.

## Run it

You need Node 20 or newer. There is nothing to install.

```bash
git clone https://github.com/aradyaacovi/vc-deal-pipeline.git
```

```bash
cd vc-deal-pipeline && npm start
```

Then open http://localhost:8080. To run the 45 tests, use `npm test`.

## Read more

- [Technical details](docs/TECHNICAL.md): the full flow, the code structure and the tests
- [How each measure is defined](docs/METRICS.md)

[MIT license](LICENSE)
