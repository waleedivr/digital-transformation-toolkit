# Digital Transformation Toolkit

Five working templates and a short guide for running a digital transformation
assessment that ends in a roadmap someone can approve and deliver.

Written from consulting practice: each template asks for the numbers and the
owners that make a plan real, not for a slide of ambitions.

## What is inside

| File | What it gives you | Time to complete |
| --- | --- | --- |
| [`templates/01-current-state-assessment.md`](templates/01-current-state-assessment.md) | capability maturity scoring, pain inventory with costs, systems landscape, constraints, readiness score | 2-3 workshops |
| [`templates/02-transformation-roadmap.md`](templates/02-transformation-roadmap.md) | objectives with baselines and targets, workstreams, initiative backlog, waves with gates, budget, governance | 1 workshop + write-up |
| [`templates/03-prioritization-matrix.md`](templates/03-prioritization-matrix.md) | weighted scoring across value, urgency, feasibility, effort and strategic fit, quadrants, capacity check | 1 workshop |
| [`templates/04-kpi-framework.md`](templates/04-kpi-framework.md) | KPI definition block, outcome and adoption metrics, reporting rhythm, benefit tracking | half a day |
| [`templates/05-adoption-plan.md`](templates/05-adoption-plan.md) | affected groups, stakeholder map, communication plan, training, 30-day support, go-live checklist | 1 workshop per group |
| [`GUIDE.md`](GUIDE.md) | a five-week path through the templates, plus the five ways this usually goes wrong | read first |

## The method in one page

1. **Assess.** Score each business capability 1-5, quantify the pain, list the
   shadow spreadsheets and the single points of failure. End with three
   problems and a readiness score.
2. **Prioritise.** Score candidate initiatives on five weighted criteria and
   check them against real delivery capacity. Overrides are allowed and must be
   recorded with the approver's name.
3. **Roadmap.** Three objectives, each with a baseline, a target and a date.
   Deliver in waves with a gate between them: prove a number before scaling.
4. **Measure.** Every KPI has a source system and an owner. Finance agrees the
   benefit measurement before the project starts.
5. **Adopt.** Name what each group loses, train on the real process, support the
   first 30 days, and hold the post-go-live review.

## Who it is for

- Consultants running an assessment for a client
- Internal transformation, PMO or CIO leads who need a structure that survives
  contact with operations
- Founders and general managers of mid-sized companies who are about to spend
  real money on systems and want the plan first

## How to use it

Copy the repository, or copy a single template into your own document:

```bash
git clone https://github.com/waleedivr/digital-transformation-toolkit.git
cd digital-transformation-toolkit
cp templates/01-current-state-assessment.md my-assessment.md
```

Each template starts with how to use it, then the tables to fill. Delete the
guidance text when you publish the filled document.

Everything is plain Markdown: it works in GitHub, Obsidian, Notion, Google Docs
or Word without conversion.

## Conventions

- Money and time are always written as a number with a period, e.g. "EGP 42,000
  per month" or "4 hours per week across 3 people".
- Every table has an owner column, because work without an owner does not
  happen.
- Scores use a 1-5 scale and the scale is defined next to the table.

## Structure

```
digital-transformation-toolkit/
├── GUIDE.md
├── README.md
├── LICENSE
└── templates/
    ├── 01-current-state-assessment.md
    ├── 02-transformation-roadmap.md
    ├── 03-prioritization-matrix.md
    ├── 04-kpi-framework.md
    └── 05-adoption-plan.md
```

## License

MIT. See [LICENSE](LICENSE). Use it, change it, put your own name on the
deliverable.
