# Crew Toolkit — sources

This lists where each part of the app comes from, so it can be checked and kept up to date.

A scheduled check runs on the 1st of every month. It works through this list and checks every link in the app. If something has changed, it opens a pull request that explains the change in plain English, with the source, for Paul to approve. **Nothing changes on the live app until that pull request is merged.** If nothing has changed, no pull request is opened.

## Rules for any update

- Every change cites an official source, linked in the pull request.
- Facts only, in our own words. No text copied from JRCALC (© AACE) or any other subscription source, and no drug doses.
- Hospital codes come from Paul. The check never changes them.
- If a source is unclear or only partly readable, nothing is changed. It goes in the pull request under "Needs your judgement".
- Only the parts affected by a change are edited. index.html stays a single self-contained file.
- The ECG "What to do" pointers (the `DO` list in index.html) are short summaries in our own words, each with its sources named. Keep them that way: no doses, nothing copied from JRCALC.
- "My notes" on the ECG screen are stored only on the user's phone (browser storage). They are never in this repo and the check never touches them.
- The Abdominal screen's causes and tests (the `REG`, `TESTS` and `C` lists in index.html) are written in our own words. The order of causes comes from how well each one fits the regions selected — a teaching aid, not a diagnosis. Keep the wording plain and the cautions about negative signs.

## Screen by screen

| Screen | What the app holds | Source | Version in app | Last checked |
|---|---|---|---|---|
| NEWS2 | Scoring bands, aggregate score, risk bands, clinical response | Royal College of Physicians — [NEWS2](https://www.rcp.ac.uk/resources/national-early-warning-score-news-2/) | December 2017 | 1 Dec 2026 |
| Overdose | Arithmetic only. No toxic thresholds are stored — the user enters them from TOXBASE | — | — | — |
| Guidance | 15 cards: "At hospital / Convey if / Alternative" summaries, each linking to the live source (list below) | NICE, JBDS, BSPED | As linked | 1 Dec 2026 |
| Imaging | CT head and cervical spine decision tools | NICE [NG232](https://www.nice.org.uk/guidance/ng232/resources) imaging algorithms | 2023 | 1 Dec 2026 |
| Bloods | Typical UK adult reference ranges; NT-proBNP cut-offs | General UK laboratory ranges; NICE NG106 for NT-proBNP | — | — |
| Under 2s | Developmental milestones | General developmental norms | — | — |
| Under 2s | Routine immunisation schedule, 8 weeks to 3 years 4 months | UKHSA — [The complete routine immunisation schedule](https://www.gov.uk/government/publications/the-complete-routine-immunisation-schedule) | From 1 September 2026 | 1 Dec 2026 |
| Maps | Hospital map links (list below) | Trust websites | — | 1 Dec 2026 |
| ECG | STEMI thresholds (Normal ranges card) | [Fifth Universal Definition of Myocardial Infarction](https://www.ahajournals.org/doi/10.1161/CIR.0000000000001477) (ESC/ACC/AHA/WHF), section 13 and table 5. Posterior (V7–V9) and right-sided (V3R–V4R) figures from the Fourth (2018) | 2026 (Fourth, 2018, for posterior and right-sided values) | 1 Dec 2026 |
| ECG | "What to do" pointers — arrhythmias, heart block, pacing, defibrillation with implanted devices | Resuscitation Council UK — [Adult ALS guidelines](https://www.resus.org.uk/library/2025-resuscitation-guidelines/adult-advanced-life-support-guidelines) and its tachyarrhythmia and bradyarrhythmia algorithms | 2025 guidelines; tachyarrhythmia algorithm V3, March 2026 | 1 Dec 2026 |
| ECG | "What to do" pointers — hyperkalaemia | Resuscitation Council UK — [Special circumstances](https://www.resus.org.uk/library/2025-resuscitation-guidelines/special-circumstances-guidelines) | 2025 | 1 Dec 2026 |
| ECG | "What to do" pointers — STEMI, NSTEMI and chest pain | NICE [NG185](https://www.nice.org.uk/guidance/NG185/chapter/Recommendations) (acute coronary syndromes) and [CG95](https://www.nice.org.uk/guidance/CG95/chapter/1-Guidance) (chest pain) | As published | 1 Dec 2026 |
| ECG | "What to do" pointers — bundle branch block, paced rhythm, posterior MI, left main pattern | [ESC guidelines for acute coronary syndromes](https://academic.oup.com/eurheartj/article/44/38/3720/7243210) | 2023 | 1 Dec 2026 |
| ECG | "What to do" pointers — AF and flutter | NICE [NG196](https://www.nice.org.uk/guidance/ng196) | Last updated June 2021 | 1 Dec 2026 |
| ECG | "What to do" pointers — pericarditis | [RCEM Learning — pericarditis](https://www.rcemlearning.co.uk/reference/pericarditis/) | — | 1 Dec 2026 |
| Abdominal | The nine regions, what lies in each, and pain that can come from outside the abdomen | Standard anatomy | — | 1 Dec 2026 |
| Abdominal | How to do the examination tests (Murphy's, McBurney's, Rovsing's, psoas, obturator, percussion and rebound, cough, heel drop, guarding, renal angle, Kehr's, Cullen's and Grey Turner's, Carnett's, aorta, hernia, testes, bladder) | Standard clinical examination technique. Murphy's sign in older people: [Murphy's sign, acute cholecystitis and elderly people](https://pubmed.ncbi.nlm.nih.gov/8632396/) | — | 1 Dec 2026 |
| Abdominal | Causes for each region, and the "Don't miss" list | Ectopic pregnancy: NICE [NG126](https://www.nice.org.uk/guidance/ng126/chapter/symptoms-and-signs-of-ectopic-pregnancy-and-initial-assessment). Ruptured AAA: NICE NG156. Testicular torsion: NCEPOD [Twist and Shout](https://www.hqip.org.uk/report/ncepod-twist-and-shout/). Pre-eclampsia: NICE NG133. DKA: JBDS. Urine dipsticks in people aged 65 and over: UKHSA UTI diagnostic tools | As published | 1 Dec 2026 |

## Guidance cards

| Card | Source |
|---|---|
| Suspected sepsis — 16 and over | [NICE NG253](https://www.nice.org.uk/guidance/ng253) |
| Stroke and TIA | [NICE NG128](https://www.nice.org.uk/guidance/ng128) |
| Acute coronary syndromes | [NICE NG185](https://www.nice.org.uk/guidance/ng185/resources) |
| Suspected PE | [NICE NG158 visual summary](https://www.nice.org.uk/guidance/ng158/resources/visual-summary-pdf-11193380893) |
| DKA — adults | [JBDS, hosted by ABCD](https://abcd.care/resource/management-diabetic-ketoacidosis-dka-adults) |
| DKA — children and young people | [BSPED](https://www.bsped.org.uk/clinical-resources/bsped-dka-guidelines/) |
| Head injury — CT imaging | [NICE NG232](https://www.nice.org.uk/guidance/ng232/resources) |
| Suspected DVT | [NICE NG158 visual summary](https://www.nice.org.uk/guidance/ng158/resources/visual-summary-pdf-11193380893) |
| Low back pain and sciatica | [NICE NG59](https://www.nice.org.uk/guidance/ng59) |
| Nosebleeds (epistaxis) | [NICE CKS](https://cks.nice.org.uk/topics/epistaxis-nosebleeds/) |
| Falls and long lie | [NICE NG249](https://www.nice.org.uk/guidance/ng249) |
| Suspected sepsis — under 16 | [NICE NG254](https://www.nice.org.uk/guidance/ng254) |
| Suspected sepsis — pregnant or recently pregnant | [NICE NG255](https://www.nice.org.uk/guidance/ng255) |
| Asthma | [NICE NG245](https://www.nice.org.uk/guidance/ng245) |
| Asthma pathway | [NICE NG244](https://www.nice.org.uk/guidance/ng244) |

For each card, look for: guidance updated, withdrawn, replaced or renumbered; recommendations that change what the "At hospital", "Convey if" or "Alternative" lines say; links that no longer open the right page.

## Maps

| Hospital | Link |
|---|---|
| Castle Hill | [Map (PDF)](https://www.nlg.nhs.uk/wp-content/uploads/2023/03/Castle-Hill-Hospital-Map.pdf) |
| Dove House Hospice | No map |
| Goole | [Map (PDF)](https://www.nlg.nhs.uk/wp-content/uploads/2023/03/Goole-2d-NOVEMBER-2022.pdf) |
| Grimsby — Diana, Princess of Wales | [Map (PDF)](https://www.nlg.nhs.uk/wp-content/uploads/2023/03/Diana-Princess-of-Wales-Hospital-internal-2D-2025.pdf) |
| Hull Royal Infirmary | [Map (PDF)](https://www.hey.nhs.uk/wp/wp-content/uploads/2024/04/Hull-Royal-Infirmary-Site-Map.pdf) |
| Scunthorpe General | [Map (PDF)](https://www.nlg.nhs.uk/wp-content/uploads/2023/03/SCUNTHORPE-2d-NOVEMBER-2022.pdf) |

Look for: links that no longer open, and newer versions of the same map on the same trust website.

## Open items

- **Fifth Universal Definition of Myocardial Infarction — closed 1 Dec 2026.** Section 13 / table 5 checked: the J-point ST elevation thresholds (V2–V3 by sex and age, 1 mm in other leads) and the use of Sgarbossa criteria for LBBB or pacing match the app. The Fifth gives no figures for V7–V9 or V3R–V6R, so those stay attributed to the Fourth. Its list of acute coronary occlusion patterns (de Winter, Wellens, hyperacute T waves, Aslanger, "South African flag" sign) was reported to Paul as possible new ECG examples — not added.
- **Sepsis (NICE NG253, NG254, NG255).** Updates in progress: procalcitonin (16 and over), paediatric early warning score (under 16), maternity early warning score (pregnancy). Check whether the cards need changing when they publish.
- **Ectopic pregnancy (NICE NG126).** Update in progress. Recheck the "Don't miss" wording when it publishes.
