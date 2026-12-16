<div align="center">

# Hi, I'm Subhash 👋

**Data engineer in Hyderabad.** I build pipelines on Microsoft Fabric that move data from messy to useful.

### [🌐 View the live site →](https://data2subhash.github.io/portfolio/)

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric">
<img src="https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white" alt="PySpark">
<img src="https://img.shields.io/badge/SQL-336791" alt="SQL">
<img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Learning-Databricks-FF3621?logo=databricks&logoColor=white" alt="Learning Databricks">

<br><br>

<img src=".github/preview.png" alt="Portfolio preview on desktop" width="78%">
&nbsp;
<img src=".github/preview-mobile.png" alt="Portfolio preview on a phone" width="18%">

</div>

---

## What's inside

This is the source of my portfolio website: a single static page with no build step and no framework.

- **Hand-drawn style.** The architecture sketches, the doodle and the margin notes all share one Excalidraw-like look.
- **Six real pipelines.** Each one has a clickable architecture sketch and a two-page case study PDF.
- **Calm motion.** The doodle draws itself and data dots flow bronze → silver → gold. Everything stays still for people who turn on reduced motion.
- **Works on phones.** The side menu becomes a top bar and every section stacks.

## The pipelines

| # | Pipeline | What it does | Role |
|:-:|:---|:---|:---|
| 01 | [Checkout Recovery](https://github.com/Data2Subhash/checkout-recovery-pipeline) | Joins 7 sources every hour into a ranked call list | Built by me |
| 02 | [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) | ~120 app tables into one clean row per learner | Built by me |
| 03 | [Hourly Payments](https://github.com/Data2Subhash/hourly-payments-pipeline) | Failed payments reach sales within the hour | Built by me |
| 04 | [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) | Two ad platforms, one set of tables | Co-built |
| 05 | [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue) | GA4 behaviour decides the next email | Maintained with my team |
| 06 | [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights) | Calls → transcript → LLM form → code checks | Worked on this |

## Run it locally

```bash
git clone https://github.com/Data2Subhash/portfolio.git
cd portfolio
python -m http.server 5179
```

Then open <http://localhost:5179>.

## Deploy

It's plain HTML, so any static host works. On Vercel: import the repo, leave the build command empty and keep the output directory as the repo root.

## Folder map

```
index.html            the whole site: markup, styles and scripts
assets/
  photo.jpg, avatar.jpg
  diagrams/           architecture sketches (one per pipeline)
  pdf/                two-page case studies
  logos/              company and tool logos
```

---

<div align="center">

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Project details are simplified. No company data is shown. © 2026 Subhash B. Company and tool logos belong to their owners.</sub>

</div>
