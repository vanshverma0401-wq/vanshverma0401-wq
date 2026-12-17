<picture>
  <source media="(max-width: 600px)" srcset="assets/profile/portfolio-hero-mobile.svg">
  <img src="assets/profile/portfolio-hero.svg" alt="Vansh Verma. Make data useful. Then build on it. Python and SQL data workflows, analytics and software products. Minneapolis; class of 2027. Individual academic Fragrance pipeline: 23.9M reviews parsed, 57.4K products and 1.25M joined review rows." width="100%">
</picture>

<p align="center"><a href="#research"><strong>01 &nbsp; Research ↓</strong></a> &nbsp; · &nbsp; <a href="#selected-work"><strong>02 &nbsp; Work ↓</strong></a> &nbsp; · &nbsp; <a href="#the-toolkit"><strong>03 &nbsp; Toolkit ↓</strong></a> &nbsp; · &nbsp; <a href="#about"><strong>04 &nbsp; About ↓</strong></a> &nbsp; · &nbsp; <a href="https://vanshverma0401-wq.github.io/vanshverma0401-wq/"><strong>Interactive portfolio ↗</strong></a></p>

I'm Vansh, an **M.S. Data Science student** at the University of St. Thomas. I study when a model's reported results hold up, from information leakage in NBA win-probability forecasts and AI coding agents reviewing each other's work to re-testing my own co-authored preprint, and I build Python and SQL pipelines, Snowflake/dbt models and PySpark data lakes. Each repo states what it proves and what it doesn't.

**University of St. Thomas · 4.0/4.0 GPA · Expected May 2027**<br>
Minneapolis, MN

## Research

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/nba-forecast-leakage">Information leakage in NBA win-probability forecasts</a></h3>
      <p>Full-season aggregates cut apparent logistic log loss by 0.028 nats per game on 6,150 test games, and by 0.029 on 5,909 earlier-era games. Version 1.0.0 with a working paper, December 2026.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/second-pass-lab">Second Pass Lab</a></h3>
      <p>When should a coding agent act on another agent's review? Claude Code and Codex review each other's programs, and every review claim is checked by running it. Across 253 live sessions, checking almost never changed the feedback, and the check blocked all 25 deliberately false claims. Version 1.0.0, exploratory research.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/forward-forward-reconstruction">Forward-Forward reconstruction</a></h3>
      <p>An independent re-evaluation of the AMSGA preprint (arXiv:2605.18804, with Salar Beigzad). The full method fell 3.3 points short of a matched baseline on MNIST; a local variant beat it on all five seed pairs (+2.2 on MNIST, +1.9 on Fashion-MNIST). Version 0.2.0; report in preparation.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/founding-lines">Founding Lines</a></h3>
      <p>A turn-based strategy world for studying how the way options are presented shapes language-model decisions; in four exploratory shuffled-order games, two small models each picked the first listed option in 7 of 8 opening choices. Version 1.0.1, with an offline replay viewer and a working paper.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/basketball-stat-builder">Basketball Stat Builder</a></h3>
      <p>Human-in-the-loop shot review for practice video, with suggested shots, an editable shot log and a stat line. Prototype; a measured two-reviewer check is planned.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vanshverma0401-wq/fingerprint-2026-12-16">Acreline: sealed home-value forecasts</a></h3>
      <p>Forecasts for 27,737 U.S. ZIP codes, sealed before January to April 2027 was observed. The public commit holds only their SHA-256 fingerprints, so the forecasts can be scored honestly once the real values are published. In progress; scoring after the 2027 values are published.</p>
    </td>
  </tr>
</table>

Each project was developed collaboratively with AI assistance; each repository states the roles.

## Selected work

<img src="assets/profile/work-title.svg" alt="Proof, in the details. Pipelines, experiments and products." width="100%">

<table>
<tr>
<td width="44%" valign="top">
<sub>01 / FEATURED · DATA ENGINEERING &amp; AI</sub>
<h2>Zomato<br>AI Data Pipeline</h2>
<p>Private S3 CSVs → Snowflake → tested dbt models, orchestrated through a manual Airflow workflow in Docker.</p>
<h3>17 models · 28 passing data tests</h3>
<p>10,000,000 generated orders<br>22,998,179 generated order items.</p>
<p><strong>Python · SQL · Snowflake · dbt<br>Airflow · Docker · Hosted OpenAI</strong></p>
<a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline"><strong>Inside the project ↗</strong></a> · <a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline/blob/main/docs/CASE_STUDY.md">Case study</a>
</td>
<td width="56%" valign="top">
<sub>VERIFIED WORKFLOW / SAVED EVIDENCE</sub>
<p><a href="https://raw.githubusercontent.com/vanshverma0401-wq/zomato-ai-data-pipeline/7abe336f61a04636a90d9244e25601672f458595/portfolio/screenshots/16-project-overview.jpg"><img src="https://raw.githubusercontent.com/vanshverma0401-wq/zomato-ai-data-pipeline/7abe336f61a04636a90d9244e25601672f458595/portfolio/screenshots/16-project-overview.jpg" alt="Saved Zomato project overview: 10 million generated orders, 22,998,179 order items, 17 dbt models, 28 passing data tests and three bounded AI features" width="500"></a></p>
<p><strong>Three AI features, with review gates.</strong><br>Structured review enrichment, hosted-embedding RAG with checked source IDs, and SQL generation → inspection → execution.</p>
<p><sub>Built from <a href="https://www.youtube.com/watch?v=kYwaNMQ3XT8">Darshil Parmar’s tutorial</a> and extended, with AI coding assistance. Order and review data are tutorial-generated. Cloud resources were shut down after the final run; code, tests and screenshots remain.</sub></p>
<a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline/blob/main/portfolio/README.md">Example gallery</a> · <a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline/blob/main/docs/VERIFICATION.md">Verification and limits</a>
</td>
</tr>
</table>

<table>
<tr>
<td width="44%" valign="top">
<sub>02 / FEATURED · DATA ENGINEERING</sub>
<h2>Fragrance<br>Data Lake</h2>
<p>Finding structure in millions of reviews. A PySpark and AWS S3 workflow for ingestion, cleaning, joins and curated analytical tables.</p>
<h3>23.9M → 1.25M</h3>
<p>Amazon review rows parsed → joined fragrance-review rows.</p>
<p><strong>PySpark · Spark SQL · Amazon S3<br>ETL · Parquet · Data quality</strong></p>
<a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark"><strong>Inside the project ↗</strong></a> · <a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark/tree/main/src">Source code</a>
</td>
<td width="56%" valign="top">
<sub>VISUAL RESULT / SEPARATE PARFUMO BRANCH</sub>
<p><a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark/blob/main/assets/brand_rating_support.png"><img src="assets/profile/fragrance-brand-ratings.png" alt="Weighted brand ratings with rating counts from the separate 30,046-record Parfumo analysis; not Amazon-review results" width="500"></a></p>
<p><strong>What makes a fragrance stand out?</strong><br>Brand ratings, with the support behind each result.</p>
<p><sub>Individual graduate project (SEIS 745) on AWS EMR. Metadata for 57,428 products. Chart is from a separate 30,046-record Parfumo dataset.</sub></p>
<a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark/tree/main/data/derived">Derived results</a> · <a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark/tree/main/examples/synthetic">Recovery demo</a>
</td>
</tr>
</table>

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>03 / DATABASE DESIGN</sub>
      <h3><a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model">NBA Oracle Relational Model ↗</a></h3>
      <a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model"><img src="assets/profile/oracle-schema.svg" alt="Conceptual diagram of the five-table fictional-data Oracle demo" width="420"></a>
      <p>Model rosters, games and player statistics, then answer scoring and team-comparison questions.</p>
      <p><strong>Oracle SQL · PL/SQL · Constraints · Joins · Views</strong></p>
      <p><sub>Individual project (SEIS 630). Original seven-table design with an audit table, foreign keys, views and indexes; this repo adds a five-table demo with fictional data.</sub></p>
      <a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model/blob/main/coursework/final_schema.sql">Original DDL</a> · <a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model/blob/main/analysis_queries.sql">Queries</a> · <a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model/tree/main/verification">Checks</a>
    </td>
    <td width="50%" valign="top">
      <sub>04 / TIME-SERIES ANALYTICS</sub>
      <h3><a href="https://github.com/vanshverma0401-wq/zillow-housing-market-analysis">Zillow Housing Analysis ↗</a></h3>
      <a href="https://github.com/vanshverma0401-wq/zillow-housing-market-analysis"><img src="assets/profile/zillow-home-value-trends.png" alt="Zillow home-value trends across selected metropolitan groups" width="420"></a>
      <p>Six business questions, 18 charts and a 50-metro forecasting benchmark with a chronological train/test split.</p>
      <p><strong>Pandas · GeoPandas · scikit-learn · XGBoost</strong></p>
      <p><sub>Team project with Jake Holley and Miranda Dahl. In the benchmark, a Ridge model cut 24-month forecast error (MAE) from about $24.8k to $13.4k versus a no-change baseline, on historical data. Data provided by Zillow Group.</sub></p>
      <a href="https://github.com/vanshverma0401-wq/zillow-housing-market-analysis/blob/main/FINAL_PROJECT.md">Final project</a> · <a href="https://github.com/vanshverma0401-wq/zillow-housing-market-analysis/blob/main/REPLAY_EXTENSION.md">Benchmark</a>
    </td>
  </tr>
</table>

### More work

| Project | What it is | Stack |
| --- | --- | --- |
| [Healthcare ML](https://github.com/vanshverma0401-wq/healthcare-ml-operations-analysis) | Six-person team project on synthetic data: billing classification, feature engineering, 5-fold cross-validation, and a follow-up evaluation that reports weak signal honestly. All members worked across every stage | scikit-learn, XGBoost, Pandas |
| [NBA Bench Impact](https://github.com/vanshverma0401-wq/nba-bench-impact-analysis) | Individual analysis of 572 player-season records (2023–24) and a 185-player bench cohort, with tests | Pandas, Matplotlib, pytest |
| [Data & AI Workforce](https://github.com/vanshverma0401-wq/ai-workforce-tableau-dashboard) | Salary dashboard from 637 records (2020–22): data prep, calculated fields, KPIs. Team project with Denny Hoang, built together | Tableau, Tableau Prep |
| [Anthony Edwards Dashboard](https://github.com/vanshverma0401-wq/anthony-edwards-power-bi-dashboard) | Five seasons and 381 games with season trends and win/loss splits. Team project with Denny Hoang, built together | Power BI, Power Query, DAX |
| [SetFlow](https://github.com/vanshverma0401-wq/setflow-product-case-study) | Private iOS strength-training app in development. I direct the product, rules, review and testing; AI agents wrote most of the code. [94-second walkthrough](https://setflow-review-nov03.vanshverma0401.chatgpt.site/watch.html#momentum) | SwiftUI, SwiftData |
| [Fragrance Wardrobe Intelligence](https://github.com/vanshverma0401-wq/fragrance-wardrobe-intelligence) | Individual Python CLI for rotation, coverage and cost per wear, on a fictional demo collection, with 22 tests | Python, unittest |

Every project links to its source, methods and attribution. Click a visual to open the project.

## The toolkit

<img src="assets/profile/toolkit-title.svg" alt="Skills, with something to show. Tools connected to the work above." width="100%">

<table>
<tr>
<td width="33%" valign="top">
<sub>A / DATA ENGINEERING</sub>
<h3>Structure<br>the data.</h3>
<p>Ingest, clean, join and model.</p>
<p><strong>Python · SQL<br>PySpark · Spark SQL<br>Amazon S3 · Snowflake · Parquet<br>dbt · Airflow · Docker<br>Oracle · Relational design<br>ETL · Data quality</strong></p>
<p><a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline">Snowflake/dbt workflow ↗</a><br><a href="https://github.com/vanshverma0401-wq/fragrance-data-lake-pyspark">PySpark pipeline ↗</a><br><a href="https://github.com/vanshverma0401-wq/nba-oracle-relational-model">Relational model ↗</a></p>
</td>
<td width="34%" valign="top">
<sub>B / ML, ANALYTICS &amp; BI</sub>
<h3>Test<br>the question.</h3>
<p>Explore, establish a baseline and evaluate.</p>
<p><strong>Pandas · NumPy<br>scikit-learn · XGBoost<br>Feature engineering<br>Time-aware evaluation<br>Tableau · Power BI</strong></p>
<p><a href="https://github.com/vanshverma0401-wq/zillow-housing-market-analysis/blob/main/REPLAY_EXTENSION.md">Time-split benchmark ↗</a><br><a href="https://github.com/vanshverma0401-wq/healthcare-ml-operations-analysis/blob/main/REPLAY_EXTENSION.md">ML evaluation ↗</a></p>
</td>
<td width="33%" valign="top">
<sub>C / PRODUCT &amp; SOFTWARE</sub>
<h3>Build<br>the experience.</h3>
<p>Connect logic to a useful workflow.</p>
<p><strong>SwiftUI · SwiftData<br>Python command-line tools<br>Local state · Persistence<br>Input validation<br>Hosted OpenAI · Embeddings<br>RAG · SQL generation guards<br>AI-assisted development &amp; review</strong></p>
<p><a href="https://github.com/vanshverma0401-wq/setflow-product-case-study">SetFlow case study ↗</a><br><a href="https://github.com/vanshverma0401-wq/fragrance-wardrobe-intelligence">Local CLI ↗</a><br><a href="https://github.com/vanshverma0401-wq/zomato-ai-data-pipeline/blob/main/docs/FEATURES.md">Hosted AI examples ↗</a></p>
</td>
</tr>
</table>

## About

<img src="assets/profile/about-title.svg" alt="Curious by default. Practical by choice." width="100%">

I enjoy the full path from a messy dataset to a table or chart someone can act on: ingest it, clean it, model it, test it.

Before my master’s I spent Dec 2021 to Feb 2023 at **Cognizant**, first as a trainee and then as a Programmer Analyst, working in a team on Angular and Java/Spring applications with REST APIs and SQL, and debugging across the front end, API and database.

**Good work starts with a conversation.** I'm happy to talk about research, data work or any of the projects here.

<p><a href="https://www.linkedin.com/in/vansh-verma-403377333/"><strong>Connect on LinkedIn ↗</strong></a> &nbsp; · &nbsp; <a href="https://vanshverma0401-wq.github.io/vanshverma0401-wq/">Interactive portfolio ↗</a> &nbsp; · &nbsp; <a href="https://github.com/vanshverma0401-wq?tab=repositories">Browse the repositories ↗</a></p>

<sub>BUILD WITH INTENT. VERIFY THE RESULT. &nbsp; / &nbsp; <a href="assets/profile/source-manifest.json">Visual sources &amp; attribution</a></sub>
