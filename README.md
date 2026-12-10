<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/data-line.png">
  <img src="assets/data-line.gif" alt="A pixel-art train pulls out of Data Line station under a sunset skyline.">
</picture>

# Johnson Chang

**Data & AI Engineer · M.S. in Applied Data Science, USC**

I’m exploring how to build **AI agents** that help people investigate a question. Two problems I’m working on are finding relevant coverage in financial news and tracing a data-quality warning back to the check that raised it.

At USC, I built data pipelines that helped researchers choose language models for a course assistant handling **50K+ interactions a week**. At AllSumJobs, I trained a recommender to find courses a user might want to take next.

I’m looking for full-time roles building data platforms, retrieval systems, and AI applications.

<p>
  <a href="https://www.linkedin.com/in/johnson-chang/"><img src="assets/link-linkedin.png" width="28" height="28" align="absmiddle" alt=""> LinkedIn</a> &nbsp;
  <a href="mailto:johnson.work1998@gmail.com"><img src="assets/link-email.png" width="28" height="28" align="absmiddle" alt=""> Email</a> &nbsp;
  <a href="https://github.com/johnson70630?tab=repositories"><img src="assets/link-repositories.png" width="28" height="28" align="absmiddle" alt=""> All repositories</a>
</p>

## Ride the Data Line

<table>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/FiNN-AI"><img src="assets/finn-newsstand.png" alt="Explore FiNN-AI at the pixel-art platform newsstand"></a>
</td>
<td valign="top">

### FiNN-AI Newsstand

Ask FiNN-AI a question like “What does a rate cut mean, and how is it showing up in the news?” This financial news assistant searches articles and a glossary so it can explain a term alongside the coverage that mentions it.

<details>
<summary>Follow a question through LangGraph</summary>

The workflow breaks the question into tasks, searches by embedding similarity, and filters the results by keyword. FinBERT labels the sentiment of matching headlines and excerpts. When the search finds context, the answer step asks the model to cite the retrieved material. [Read the workflow →](https://github.com/johnson70630/FiNN-AI/blob/main/backend/services/rag_service.py)

</details>

[Explore FiNN-AI →](https://github.com/johnson70630/FiNN-AI)

</td>
</tr>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/Real-Time-Blockchain-Analytics"><img src="assets/ingestion-station.png" alt="Explore Real-Time Blockchain Analytics"></a>
</td>
<td valign="top">

### Ingestion Station

I led a USC Blockchain Club team building two ways to explore blockchain data. Researchers could query on-chain activity in Snowflake, and newcomers could ask a question and get an explanation with citations to the documentation.

<details>
<summary>Explore the pipeline and the assistant</summary>

On the analytics side, Kafka and Spark Structured Streaming carried **2M+ on-chain events** into partitioned files on S3. On the assistant side, I combined keyword and embedding search in Qdrant, reranked the documents, and checked whether the cited passages supported each answer.

</details>

[Explore the streaming pipeline →](https://github.com/johnson70630/Real-Time-Blockchain-Analytics)

</td>
</tr>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/Defi-Data-Pipeline"><img src="assets/warehouse-junction.png" alt="Explore the DeFi Data Pipeline"></a>
</td>
<td valign="top">

### Warehouse Junction

This project turns individual Uniswap V3 swaps into tables you can explore in a Streamlit dashboard. Each run picks up where the previous batch ended.

<details>
<summary>Trace a swap into the warehouse</summary>

Airflow extracts swap events from The Graph and writes them to S3. Snowflake loads those records, then dbt transforms them into the tables behind the dashboard.

</details>

[DeFi Data Pipeline →](https://github.com/johnson70630/Defi-Data-Pipeline)

</td>
</tr>
<tr>
<td width="36%" valign="top">
<a href="https://github.com/johnson70630/AI-Analytics-Data-Platform"><img src="assets/observability-depot.png" alt="Explore the AI Analytics Data Platform"></a>
</td>
<td valign="top">

### Observability Depot

I built a Databricks platform for a simulated chatbot product. A read-only LangGraph agent helps an engineer trace a warning to the underlying checks. In the demo, **all 9 tasks finished**, while a separate health snapshot showed **4 warnings across 48 checks**. [View the captured results →](https://github.com/johnson70630/AI-Analytics-Data-Platform#daily-health-review)

[Try the freshness puzzle ↓](#freshness-puzzle)

[AI Analytics Data Platform →](https://github.com/johnson70630/AI-Analytics-Data-Platform) · [Explore the dbt user-history model →](https://github.com/johnson70630/AI-Analytics-Data-Platform/blob/main/dbt/models/silver/dim_user.sql)

</td>
</tr>
</table>

## Selected experience

- **USC Viterbi · Research Assistant (Data Engineering & AI).** I evaluated **10+ language models** using benchmarks and user feedback to compare answer quality, retrieval accuracy, latency, and cost. I also built a LangGraph agent that read failed-job logs and suggested fixes for engineers to review. It cut time spent troubleshooting recurring issues by **about 70%**.
- **AllSumJobs · Data Scientist Intern.** I used **2M+ historical interactions** to build course recommendations. I trained a two-tower model in PyTorch to represent users and courses in the same embedding space, then compared five retrieval approaches on precision and latency.
- **Capital Futures · Data Analyst.** I worked with customer service and marketing in Taipei to turn trading activity into reporting and campaign forecasts. Replacing recurring spreadsheet exports with incremental Python and MySQL jobs cut daily reporting time by **70%**.

I studied economics at Fu Jen Catholic University before earning my master’s at USC. You can also find me on [LeetCode](https://www.leetcode.com/johnson70630) and [Twitter](https://twitter.com/johnsonchang0_0).

## Experiments in math reasoning

Through NTUAI, I explored how prompting changes an LLM’s approach to math problems. The repo shows the prompts and a worked example so you can inspect the reasoning yourself. [Explore the math experiments →](https://github.com/johnson70630/Prompt-Engineering-for-Math-Problems)

## Freshness puzzle

Suppose payment rows landed ten minutes ago, but even the newest payment event is 80 hours behind the newest activity anywhere in the project. The freshness threshold is 72 hours. Which comparison explains why payments show a warning?

<details>
<summary>Compare the payment’s arrival time with the clock</summary>

That gives you ten minutes. It tells you the pipeline received a row recently. A freshly ingested row can still describe an old payment. Try the comparison that uses event time.

</details>

<details>
<summary>Compare the newest payment event with the newest project event</summary>

Exactly. The model takes the latest event time for each entity, then finds the latest across all entities. Payments trail that reference by **80 hours**, crossing the **72-hour** warning threshold. Next I’d check whether the source had newer payments to send. [Inspect the freshness SQL →](https://github.com/johnson70630/AI-Analytics-Data-Platform/blob/main/dbt/models/observability/dq_entity_freshness.sql)

</details>

<details>
<summary>Compare the Lakeflow run’s start and finish times</summary>

That measures how long the job ran. Even a quick, successful run can process older events. Check the two timestamps the freshness model takes from the data.

</details>

<details>
<summary>Open my toolbox</summary>

- **Data platforms** · Python, SQL, Databricks, Delta Lake, Kafka, Spark, Airflow, dbt, Snowflake, AWS
- **Retrieval and recommendations** · PyTorch, Hugging Face Transformers, FAISS, Qdrant
- **LLM applications** · LangChain, LangGraph, OpenAI API, FastAPI
- **Delivery and reporting** · Docker, GitHub Actions, Tableau

</details>

<details>
<summary>View my GitHub activity</summary>

<p>
  <img align="center" src="https://github-readme-stats.vercel.app/api?username=johnson70630&show_icons=true&locale=en" alt="Johnson Chang GitHub Stats" />
</p>

<p>
  <img align="center" src="https://streak-stats.demolab.com/?user=johnson70630" alt="Johnson Chang GitHub Streak" />
</p>

</details>

<details>
<summary>🎟️ Check the back of your ticket</summary>

I enjoy turning messy datasets into reliable systems—and I can make fart sounds with my hands.

</details>
