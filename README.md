<img src="./signature.svg" width="100%" alt="Yehan Namarathna · Applied AI, analytics and software · Sri Lanka">

<p align="center">
  <a href="https://www.linkedin.com/in/yehan-namarathna/"><b>LinkedIn</b></a>　 · 　<a href="https://orcid.org/0009-0004-3122-6886"><b>ORCID</b></a>　 · 　<a href="mailto:yehan.namarathna@gmail.com"><b>Email</b></a>
</p>

## Hey, I’m Yehan.

I’m a Computer Science graduate from Sri Lanka with **First Class Honours from the University of Plymouth**. I work across machine learning, business analysis and software development. My favourite part of a project is finding the question that changes what we build.

For my final year project, that question was **what got worse when accuracy went up?**

## 01　/　DermaAI

**Computer vision research**　·　Independent final year project　·　Python, TensorFlow, Flask

I trained MobileNetV2 to classify dermoscopic images across seven categories. I built a Flask interface with Grad CAM heatmaps to show which regions influenced a prediction.

<a href="./assets/dermaai_upload_screen.png"><img src="./assets/dermaai_upload_screen.png" width="32%" alt="DermaAI image upload"></a> <a href="./assets/dermaai_result_screen.png"><img src="./assets/dermaai_result_screen.png" width="32%" alt="Class scores and prediction"></a> <a href="./assets/dermaai_gradcam_screen.png"><img src="./assets/dermaai_gradcam_screen.png" width="32%" alt="Grad CAM heatmap"></a>

| On 1,549 test images | Before the final training step | After |
| :--- | ---: | ---: |
| Overall accuracy | 61.7% | **64.2%** |
| Melanoma recall | 66.3% | **43.5%** |

The final model missed 104 of 184 melanoma images. I documented the failure, the limits of the test set and the confidence rules in the model card. DermaAI is an academic prototype with no clinical validation.

[**Explore DermaAI ↗**](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190)　 · 　[Read the model card](https://github.com/YehanN-dev/DermaAI_DiagnosticTool_PUSL3190/blob/master/MODEL_CARD.md)

## 02　/　Second Look

**Interactive model evaluation**　·　Personal project　·　JavaScript, HTML, CSS, Node.js tests

What if a team can check only **100 of 1,200 predictions**? I built a browser tool to explore that constraint using a simulated fashion catalogue. Move the confidence cutoff, inspect the mistakes that still pass, or import your own labelled predictions locally.

<a href="https://github.com/YehanN-dev/second-look"><img src="https://raw.githubusercontent.com/YehanN-dev/second-look/main/cover.svg" width="100%" alt="Second Look dashboard example. At 70 percent confidence, 424 of 1,200 predictions go to review."></a>

The **70% cutoff** shown above sends 424 items to review. To stay within **100 reviews**, the demo lowers the cutoff to **40%**. That flags 99 items and catches 66 errors. The other **232 errors** are why I built a separate view for confident mistakes.

[**Explore Second Look ↗**](https://github.com/YehanN-dev/second-look)　 · 　[Download the demo](https://github.com/YehanN-dev/second-look/archive/refs/heads/main.zip)　 · 　[Inspect the tests](https://github.com/YehanN-dev/second-look/blob/main/engine.test.js)

## 03　/　Building with teams

These projects were collaborative. The links lead to the team repositories or the relevant coursework copy. The last column describes my part.

| Project | Focus | My contribution |
| :--- | :--- | :--- |
| [Gait authentication](https://github.com/YehanN-dev/AIML_PUSL3123_Group3) | Machine learning | Researched authentication methods, prepared sensor data and helped design the testing approach. |
| [VISUM](https://github.com/NSBM-Y2S2-IOT-PROJECT/KioskSystem) | Retail IoT | Assembled hardware, worked on Bluetooth Low Energy recognition and recommendation logic, and tested the kiosk. |
| [Furnish](https://github.com/Pixelated4Now/Furnish) | 3D room planning | Built backend operations for saved designs and furniture records and wrote documentation. |
| [NSBM Super App](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client) | Campus services | I added [date filters and module details](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/27), then [disabled attendance](https://github.com/NSBM-Y2S2-CGP-81/nsbm_sa_client/pull/30) when stakeholders narrowed the scope. |
| [Recipe app](https://github.com/buzzaaaaar/recipe-app-mad/pull/2) | Flutter and Firebase | Worked on authentication, navigation, recipe pages and saved recipes. |
| [Colombo air quality dashboard](https://github.com/YehanN-dev/AQI-Monitoring-System) | Software testing | Designed unit, integration and functional test cases for a dashboard using simulated data. |
| [Self checkout](https://github.com/z3r0n3br4instorm/IMR-Project-PUSL2019) | SQL Server | Designed tables and constraints, prepared sample data and checked relational integrity. |

<details>
<summary><b>More coursework in analytics, databases and simulation</b></summary>

* **Ecommerce analytics** · Data preparation and revenue prediction with Spark, Databricks and MongoDB Atlas.
* **Pizzeria ordering** · Database design, MongoDB Atlas collections and report design.
* **Monte Carlo simulation** · Python plots, output validation and documentation.

</details>

## 04　/　From the stage to the spreadsheet

As Vice President of Memberships at the **NSBM Speakers’ Club**, I worked on the details behind the welcome a new member receives. I built a Google Apps Script workflow for membership validation, email templates and delivery logs.

I also served as President of the **English Literary Association**. Public speaking still shapes how I present technical work. I want someone looking at a chart to understand what decision it changes and where the evidence runs out.

[**Let’s connect on LinkedIn ↗**](https://www.linkedin.com/in/yehan-namarathna/)
