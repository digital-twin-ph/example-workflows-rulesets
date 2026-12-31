# Workflows with rulesets, on synthetic data

A worked example for [Fieldwork](https://github.com/fieldwork-app/fieldwork). It exercises every feature of the
Apply ruleset step on data made to reach each one, and it is the test for Fieldwork
[experiment 188](https://github.com/fieldwork-app/fieldwork/blob/main/docs/experiments/188-rules-that-compute-and-show-their-table.md),
which retired Derive a value into Apply ruleset.

## The workflows

Open the project in Fieldwork, or build it from an empty canvas by following [manual.json](manual.json), which Fieldwork
shows in its Manual tab. Each workflow reads one data set from this repository: the tables by URL at a fixed commit, the clinic points as a file you download from here.

| Workflow | What it exercises |
| --- | --- |
| Which visits are under five, which had a fever, and what dose? | A category under a condition (age band, fever); a value computed under one (15 mg per kg, under 5 with a weight recorded); every comparison, *is recorded* and *is not recorded* among them; a fever threshold held as a step setting; a setting in °F refused against a temperature in °C while the rule is written |
| How many died per 10,000 houses in each district? | A value for every row with no condition, each new column's unit stated; a computed value read by a second rule; Harbour's division by zero, counted and named; two rules giving Southfield different levels, said in the preview and the run; districts no rule matches |
| How many new cases were there each week, from a cumulative count? | A rule reading the previous row, after a sort by week within place; the previous week, so East's missing week, West's repeated week and each place's first week give no value and are named; South's fall kept as computed and named |
| How many new cases were there in week 5, from one column per week? | The same sum within one row of a wide table; East's empty week 5, named |
| Which visits had a fever, by rules the reasoner runs? | Rules that only conclude categories, compiled to N3 and run by the reasoner, which records each conclusion in the evidence |
| Which clinics have the most cases? | Rules over a point layer, coloured on a map by what they concluded; counts the file stores as text, declared a number, reported unreadable, then read as numbers in Data quality, with "about 5" left unread and named |
| Which suspected cases meet the case definition? | A case definition in stages: the laboratory result, a link to a confirmed case, how the clinical definition was met, then the class read from all three. Each column has its *otherwise*; *is not* where a value must differ; the symptoms' alternatives as *or*. No case can get two classes, because every rule names what it reads. Then the classes counted in Total within groups, each a share of all |

[fieldwork-project.json.gz](fieldwork-project.json.gz) is the project as the manual builds it, exported from Fieldwork.

[scripts/make-manual.mjs](scripts/make-manual.mjs) writes manual.json, given the commit the tables are read from. To change
a step, change it there and run the script again. `node scripts/make-manual.mjs <commit> --check` writes nothing and fails
if manual.json is not what the script would write.

**All the data are made up.** No person, place or count is real. Every value is written in
[scripts/make-data.mjs](scripts/make-data.mjs), and nothing is random, so running it again gives the same files.

## The data sets

All are wide unless stated: one row per subject, one column per variable.

| File | One row per | What it is built to reach |
| --- | --- | --- |
| [data/clinic-visits.csv](data/clinic-visits.csv) | visit (12) | Ages 4, 5 and 6 either side of an under-5 rule and on it; a temperature of exactly 38.0 °C on a fever threshold; two weights and two temperatures not recorded. For a category set under a condition (age band, fever), a value computed under one (a dose from weight, under 5 only), every comparison the editor offers, *is recorded* and *is not recorded*, and a threshold held as a step setting |
| [data/districts.csv](data/districts.csv) | district (5) | Houses minus deaths for every row, with no condition. Deaths per 10,000 houses, which needs a computed value read by a second rule. Harbour has no houses, so that rate divides by zero |
| [data/cumulative-cases-by-week.csv](data/cumulative-cases-by-week.csv) | place and week (40), **long** | New cases from a cumulative count, which reads the previous row. North is clean. East has no row for week 5. South's count falls at week 7, a correction in reporting. West has week 4 twice, with different values. **The rows are not in date order**, so the rule must sort by place and week first |
| [data/cumulative-cases-wide.csv](data/cumulative-cases-wide.csv) | place (3) | The same counts, one column per week, where new cases are a sum within one row. West is left out: a week recorded twice has no single value for one cell. East's week 5 is empty |
| [data/suspected-cases.csv](data/suspected-cases.csv) | suspected case (16) | Shaped like a measles line list: a laboratory result (Positive, Negative, Pending, Indeterminate, or not recorded), a contact with a confirmed case, fever, rash, cough, coryza and conjunctivitis, and whether the clinician said the case met the definition. A blank is a value not recorded, never a No. Every class is reached: 2 laboratory confirmed, 2 discarded on a negative result, 2 linked, 2 awaiting a result, 3 clinically compatible by symptoms, 2 by the clinician, 1 discarded with no rash, 2 that cannot be classified. The expected class of each, worked independently of Fieldwork, is [expected/case-classes.csv](expected/case-classes.csv) |
| [data/clinic-locations.geojson](data/clinic-locations.geojson) | clinic (7), **points** | Placed in open sea near 0° N, 0° E so none looks real. Each count is stored as text, "34" not 34, as many exports store them; Westbury's is "about 5", which no repair reads. Bands: under 10, 10 to 29, 30 or more |

**Units**, which the practitioner describes in Fieldwork: `age_years` years, `weight_kg` kilograms, `temperature_c`
degrees Celsius; `houses`, `deaths`, `population` and `cumulative_cases` are counts. A unit that disagrees, such as a
fever threshold in °F, is a case for the editor to refuse while the rule is written, not a property of the data.

## The answers, worked by hand

| File | What it holds |
| --- | --- |
| [expected/districts.csv](expected/districts.csv) | Houses without a death, and deaths ÷ houses × 10,000, in that order of operations, at full double precision. Harbour's rate is empty |
| [expected/new-cases.csv](expected/new-cases.csv) | New cases under each meaning of "previous": the previous **row** recorded, and the previous **week** (empty when that week has no row). `says` names each row that is not plain: first week, previous week missing, cumulative fell, week recorded twice, after a week recorded twice |

West's rows from the repeated week on have no value under either meaning: two rows for one week have no single
previous one, and a guessed value would be worse than none.

## Licence

Data and scripts: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), no rights reserved. See
[LICENSE](LICENSE).
