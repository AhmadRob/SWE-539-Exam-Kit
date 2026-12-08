# SWE 539 · Software Metrics notes (archived)

> **This kit is outdated and no longer updated.**
> Use the new **Software Metrics Guide** instead: https://ahmadrob.github.io/software-metrics-guide/
> It has everything in this kit, plus one page per topic, interactive tools, a 132-term glossary, a printable book and a new 4-page cheat sheet.

Study notes for **SWE 539 Software Metrics** at KFUPM (Dr. Mohammad Alshayeb), written by Ahmed Abu Alrob.
One self-contained page, in the same style as my ICS 553 notes. The page stays online: visitors see a short notice pointing to the new guide, and can choose to keep using this kit.

**Live page:** https://ahmadrob.github.io/SWE-539-Exam-Kit/

## What is inside

| Section | Content |
|---|---|
| Formula wall | Every formula and counting rule in two tables, with which direction is "good" |
| Flashcards | 80 cards with flip, "I know it / Review again", topic filter and a review-only mode (progress is saved in your browser) |
| OO metrics | C&K (WMC, DIT, NOC, CBO, RFC, LCOM) and Li (NAC, NDC, NLM, CMC, CTA, CTM), with worked examples and a clickable inheritance tree |
| Cohesion family | LCOM1–5, Coh, TCC, LCC, CC on one worked class, plus a calculator that computes all of them for any class you type |
| Package metrics | Package cohesion, Ca, Ce, instability, with diagrams |
| Refactoring | Code smells, clone types, Extract / Inline / Move Method, Replace Temp with Query, Extract Class, smell → refactoring tables |
| Class stability, complexity, size, testing | CSM with the JPanel example, cyclomatic complexity, Halstead, MI, LOC, function points, test-case estimation and coverage |
| Smell detection | Lanza & Marinescu detection strategies, recall and precision, metric definitions |
| Ch 1–3, Empirical | Measurement, representation condition, scale types and meaningfulness, GQM and CMMI, study types, hypotheses, validity threats |
| Structure, quality, validation, data, LLMs | Structure properties, quality models and ISO 25010, defects, usability, maintainability, validation, proposing a metric, data collection, measurement and LLMs |
| Practice | 62 questions (mostly calculations) with step-by-step answers |
| Cheat sheet | `SWE539-Cheat-Sheet.pdf`, a condensed printable summary |

Works on phones, has light and dark mode, and needs no build step.

## How this site is published

1. Upload `index.html`, `SWE539-Cheat-Sheet.pdf`, `.nojekyll` and this `README.md` to the root of the `main` branch.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute the page is live at `https://<your-username>.github.io/<repo-name>/`.

## Sources

Summarised from the SWE 539 lecture slides, which draw on:

- N. Fenton and J. Bieman, *Software Metrics: A Rigorous and Practical Approach*
- S. R. Chidamber and C. F. Kemerer, "A Metrics Suite for Object Oriented Design", IEEE TSE, 1994
- W. Li, "Another metric suite for object-oriented programming", JSS, 1998
- Li & Henry (1993), Hitz & Montazeri (1995), Henderson-Sellers (1996), Briand et al. (1998), Bieman & Kang (1995), Bonja & Kidanmariam (2006), Al Dallal (2011, 2015)
- M. Alshayeb, M. Naji, M. Elish and J. Al-Ghamdi, "Towards measuring object-oriented class stability", IET Software, 2011
- M. Lanza and R. Marinescu, *Object-Oriented Metrics in Practice*, 2006
- L. Laird and M. Brennan, *Software Measurement and Estimation*, 2006
- B. Kitchenham, S. L. Pfleeger and N. Fenton, "Towards a framework for software measurement validation", IEEE TSE, 1995
- M. Fowler, *Refactoring: Improving the Design of Existing Code*, 2nd ed., 2018, and refactoring.guru
- R. C. Martin, *Agile Software Development, Principles, Patterns, and Practices*

These are personal study notes, not official course material.

## Notes on three slide values

- **Mean vs median example (Ch 2):** the slide gives mean(Y) = 3.1; the correct value is 23/7 ≈ 3.29. The conclusion does not change.
- **Package cohesion example:** the slide counts 6 relationships among 5 classes (6 / 20 = 0.3). The diagram shows 5 links; the two-way C–D association most likely counts twice because n(n − 1) counts ordered pairs.
- **Class stability example (JPanel):** the slide gives 0.726 because it writes 2/3 as 0.66 and 1/3 as 0.33. With exact fractions the value is 0.729.
