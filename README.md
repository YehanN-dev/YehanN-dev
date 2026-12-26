<img src="./signature.svg?v=2" width="100%" alt="Yehan Namarathna · Applied AI, analytics and software · Sri Lanka">

<p align="center">
  <a href="https://www.linkedin.com/in/yehan-namarathna/"><b>LinkedIn</b></a>　 · 　<a href="https://orcid.org/0009-0004-3122-6886"><b>ORCID</b></a>　 · 　<a href="mailto:yehan.namarathna@gmail.com"><b>Email</b></a>
</p>

## Hey, I’m Yehan.

**[▶ Aftertone](https://yehann-dev.github.io/aftertone/)**　 · 　**[▶ Second Look](https://yehann-dev.github.io/second-look/#limit)**　 · 　[Languages](#languages-and-tools)　 · 　[How I work](#how-i-work)　 · 　[Papers](#research-papers)　 · 　[Team projects](#building-with-teams)

I’m a Computer Science graduate from Sri Lanka with **First Class Honours from the University of Plymouth**. I work across machine learning, business analysis and software development. My favourite part of a project is finding the question that changes what we build.

> **A model labels 1,200 fashion items. You have time to check 100. Which ones would you pick?**
>
> [Set your own cutoff](https://yehann-dev.github.io/second-look/) or [start with a queue that fits](https://yehann-dev.github.io/second-look/#limit). Move the slider and watch which mistakes slip through.

<details>
<summary><b>Why did I go from skin lesion research to a fashion catalogue?</b></summary>

I wanted to show someone what a model can miss without asking them to read a research report. A blazer mistaken for a jacket is easy to picture. A queue of 424 items when you have time for 100 is easy to challenge.

The fashion predictions are simulated. The question came from my final year project.

</details>

## Languages and tools

| What I build | What I use | Explore the work |
| :--- | :--- | :--- |
| Image classifiers | `Python` · TensorFlow · Keras · Flask | [DermaAI](#dermaai) |
| Browser tools | `JavaScript` · HTML · CSS · Node.js | [Aftertone](#aftertone) · [Second Look](#second-look) |
| Mobile interfaces | `TypeScript` · React Native | [Lecture scheduling](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/27/files) |
| Mobile apps | `Dart` · Flutter · Firebase | [Saved recipes](https://github.com/buzzaaaaar/recipe-app-mad/pull/2/files) |
| Relational databases | `SQL` · SQL Server · SQLite | [Self checkout](https://github.com/z3r0n3br4instorm/IMR-Project-PUSL2019) |
| Management reports | `DAX` · Power BI · Excel | [How I check a report](#how-i-work) |
| Membership workflows | `JavaScript` · Google Apps Script · Sheets | [NSBM Speakers’ Club](#from-the-stage-to-the-spreadsheet) |

## How I work

<details>
<summary><b>01　Business analysis　/　What does this number include?</b></summary>

When I built a management dashboard in Power BI, I clarified the reporting rules, checked the source records and wrote the measures in DAX. My test for a useful report is simple. If two people select the same filters, will they agree on what the total includes?

</details>

<details>
<summary><b>02　Machine learning　/　Could the model have seen this before?</b></summary>

Two photographs of the same lesion can look like separate examples. In DermaAI I kept them in the same fold. I compared models across five folds and three random seeds, then checked recall for each class. The dataset has no patient identifiers, so I can only confirm separation by lesion.

[Read the evaluation method](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190/blob/master/MODEL_CARD.md)

</details>

<details>
<summary><b>03　Software testing　/　Does the shortcut give the right answer?</b></summary>

Second Look uses binary search to find the highest confidence cutoff that fits a team’s review limit. I checked that shortcut against all 101 whole percentage cutoffs for every limit from 0 to 1,200. I also tested what happens when two predictions have the same score.

[Inspect the tests](https://github.com/YehanN-dev/second-look/blob/main/engine.test.js)　 · 　[Try a limit of 100](https://yehann-dev.github.io/second-look/#limit)

</details>

## DermaAI

**Computer vision research**　·　Independent project　·　Python, TensorFlow, Flask

I started with MobileNetV2 for my final year project and built a Flask interface with Grad-CAM heatmaps. For version 2, I adapted a pretrained EfficientNetV2-B2 model to classify dermoscopic images across seven categories.

In repeated internal cross validation, the new model achieved a mean macro F1 of **0.675** compared with **0.480** for the MobileNetV2 baseline. On a previously used test set, its top prediction still missed **86 of 184** melanoma images.

*The original university prototype*

<a href="./assets/dermaai_upload_screen.png"><img src="./assets/dermaai_upload_screen.png" width="32%" alt="DermaAI image upload"></a> <a href="./assets/dermaai_result_screen.png"><img src="./assets/dermaai_result_screen.png" width="32%" alt="Class scores and prediction"></a> <a href="./assets/dermaai_gradcam_screen.png"><img src="./assets/dermaai_gradcam_screen.png" width="32%" alt="Grad CAM heatmap"></a>

**In the original model, overall accuracy rose from 61.7% to 64.2%. Would you choose the later model?**

<details>
<summary><b>Reveal what happened to melanoma recall</b></summary>

| On 1,549 test images | Before the final training step | After |
| :--- | ---: | ---: |
| Overall accuracy | 61.7% | **64.2%** |
| Melanoma recall | 66.3% | **43.5%** |

The university model missed 104 of 184 melanoma images. I documented the failure, the limits of the test set and the confidence rules in the model card.

</details>

DermaAI is an academic prototype with no clinical validation.

[**Explore DermaAI ↗**](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190)　 · 　[University model](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190/blob/master/docs/MODEL_CARD_v1.md)　 · 　[Version 2 model card](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190/blob/master/MODEL_CARD.md)

## Second Look

**Interactive model evaluation**　·　Personal project　·　JavaScript, HTML, CSS, Node.js tests

What if a team can check only **100 of 1,200 predictions**? I built a browser tool to explore that constraint using a simulated fashion catalogue. Move the confidence cutoff, inspect the mistakes that still pass, or import your own labelled predictions locally.

<a href="https://yehann-dev.github.io/second-look/"><img src="https://raw.githubusercontent.com/YehanN-dev/second-look/main/cover.svg" width="100%" alt="Second Look dashboard example. At 70 percent confidence, 424 of 1,200 predictions go to review."></a>

| Choose a starting point | What would you do? |
| :--- | :--- |
| [**100 reviews ↗**](https://yehann-dev.github.io/second-look/#limit) | You have 100 slots. How many mistakes will you catch? |
| [**70% cutoff ↗**](https://yehann-dev.github.io/second-look/#missed) | Inspect the most confident wrong prediction. Would you have checked it? |
| [**90% cutoff ↗**](https://yehann-dev.github.io/second-look/#strict) | Compare categories. Are 75 more errors worth 468 extra reviews? |

<details>
<summary><b>Compare the three outcomes</b></summary>

| Cutoff | Items to review | Errors flagged | Errors missed |
| :--- | ---: | ---: | ---: |
| 40% | 99 | 66 | 232 |
| 70% | 424 | 211 | 87 |
| 90% | 892 | 286 | 12 |

The 40% cutoff leaves one slot free. The next whole percentage point would take the queue over 100, and Second Look keeps identical scores together.

</details>

[**Explore Second Look ↗**](https://github.com/YehanN-dev/second-look)　 · 　[Download the demo](https://github.com/YehanN-dev/second-look/archive/refs/heads/main.zip)　 · 　[Inspect the tests](https://github.com/YehanN-dev/second-look/blob/main/engine.test.js)

## Aftertone

**Interactive writing studio**　·　Personal project　·　JavaScript, Canvas, Node.js, Playwright

When I’m speaking, I can pause before a word or hold a syllable a little longer. When I’m texting, sometimes I just add two more letters.

[![Aftertone showing the coffee example and the writing cues behind its reading](https://raw.githubusercontent.com/YehanN-dev/aftertone/main/site/share.png)](https://yehann-dev.github.io/aftertone/)

**[Open Coffee in the studio ↗](https://yehann-dev.github.io/aftertone/)** and change `orderrr` to `order`. Keep the emoji and the exclamation mark. What do you hear differently?

<details>
<summary><b>See what changed and what I tested</b></summary>

The reading moves from **Playful warmth** to **Quiet warmth**. Only one of eight writing cues changes. I wrote a [regression test](https://github.com/YehanN-dev/aftertone/blob/main/tests/engine.test.cjs) to check the reading and the seven cues that stay the same.

That still leaves a question only the writer can answer. **What did I mean?** In [My voice](https://yehann-dev.github.io/aftertone/#voice), you can see how often you chose each label in Studio. After three examples for one audience, Aftertone compares new drafts with those patterns. The labels and numbers stay in the tab until you clear them or reload.

</details>

[**Compare both drafts ↗**](https://yehann-dev.github.io/aftertone/#compare)　 · 　[Explore Aftertone](https://github.com/YehanN-dev/aftertone#readme)　 · 　[Read the research notes](https://github.com/YehanN-dev/aftertone/blob/main/docs/Research.md)

## Research papers

**Can a smaller model give a better answer about your university?**

For our [IEEE ICARC 2026 paper](https://doi.org/10.1109/ICARC68737.2026.11453838), we tested lightweight systems that retrieve university information before answering a question. We compared their factual accuracy, hallucinations and response times with those of commercial language models.

<details>
<summary><b>Two more questions I explored with coauthors in 2025</b></summary>

**ICTAR　/　How should a language model respond to a user’s tone?**

We investigated whether sentiment predictions from DistilBERT could guide how a model generates a reply. We examined temperature, top p, top k and repetition penalties.

**NSRSIT　/　How can retrieval improve answers for students?**

We reviewed 42 papers to explore how language models can use retrieved information to answer questions about student services.

</details>

## Building with teams

One of my most useful contributions to the NSBM Super App was taking a feature out of the release.

<details>
<summary><b>Trace the scope change through two merged pull requests</b></summary>

I [added date filters and module details](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/27). When stakeholders narrowed the scope, I [disabled attendance](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/30). Those two changes show how I translated a change in requirements into the interface.

</details>

<details>
<summary><b>Explore my role in seven team projects</b></summary>

The links lead to the team repositories or the relevant coursework copy. The last column describes my part.

| Project | Focus | My contribution |
| :--- | :--- | :--- |
| [Gait authentication](https://github.com/YehanN-dev/AIML_PUSL3123_Group3) | Machine learning | Researched authentication methods, prepared sensor data and helped design the testing approach. |
| [VISUM](https://github.com/NSBM-Y2S2-IOT-PROJECT/KioskSystem) | Retail IoT | Assembled hardware, worked on Bluetooth Low Energy recognition and recommendation logic, and tested the kiosk. |
| [Furnish](https://github.com/Pixelated4Now/Furnish) | 3D room planning | Built backend operations for saved designs and furniture records and wrote documentation. |
| [NSBM Super App](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client) | Campus services | I added [date filters and module details](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/27), then [disabled attendance](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/30) when stakeholders narrowed the scope. |
| [Recipe app](https://github.com/buzzaaaaar/recipe-app-mad/pull/2) | Flutter and Firebase | Worked on authentication, navigation, recipe pages and saved recipes. |
| [Colombo air quality dashboard](https://github.com/YehanN-dev/AQI-Monitoring-System) | Software testing | Designed unit, integration and functional test cases for a dashboard using simulated data. |
| [Self checkout](https://github.com/z3r0n3br4instorm/IMR-Project-PUSL2019) | SQL Server | Designed tables and constraints, prepared sample data and checked relational integrity. |

</details>

<details>
<summary><b>More coursework in analytics, databases and simulation</b></summary>

* **Ecommerce analytics** · Data preparation and revenue prediction with Spark, Databricks and MongoDB Atlas.
* **Pizzeria ordering** · Database design, MongoDB Atlas collections and report design.
* **Monte Carlo simulation** · Python plots, output validation and documentation.

</details>

## From the stage to the spreadsheet

As Vice President of Memberships at the **NSBM Speakers’ Club**, I worked on the details behind the welcome a new member receives. I built a Google Apps Script workflow for membership validation, email templates and delivery logs.

I also served as President of the **English Literary Association**. Public speaking still shapes how I present technical work. I want someone looking at a chart to understand what decision it changes and where the evidence runs out.

[**Second Look ↑**](#second-look)　 · 　[**Aftertone ↑**](#aftertone)　 · 　[**Let’s connect on LinkedIn ↗**](https://www.linkedin.com/in/yehan-namarathna/)
