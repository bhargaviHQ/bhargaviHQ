### Bhargavi Sriram

Data engineer moving into ML engineering. Most of my work is about whether SQL and data stay correct across engines: fixing backend behaviour in [Ibis](https://github.com/ibis-project/ibis), and now building ML training data and evaluations that are checked by execution rather than by eye.

[Portfolio](https://bhargaviHQ.github.io) · [LinkedIn](https://www.linkedin.com/in/bhargavi-sriram/) · [Hugging Face](https://huggingface.co/bhargavis)

#### Now

[**duckdb-text2sql**](https://github.com/bhargaviHQ/huggingface-projects/tree/main/duckdb-text2sql): a small text-to-SQL model for DuckDB that is scored by running its SQL and comparing the result, not by matching text.

- Converted Spider from SQLite to DuckDB and kept only the queries that return the same rows on both engines: [6,195 verified training examples](https://huggingface.co/datasets/bhargavis/spider-duckdb)
- Generated [DuckDB-specific examples](https://huggingface.co/datasets/bhargavis/duckdb-text2sql-synth) (list and struct columns, `QUALIFY`, lambdas), each checked against a second, independently written query
- Fine-tuned Qwen3.5-0.8B with LoRA: execution accuracy on unseen databases went from 33% to 67%, and on hand-written questions from 30% to 60%. Error analysis of the first run drove data changes for the second, which took hard questions from 1 of 13 to 6 of 13
- Continued training with reinforcement learning (GRPO) and an execution reward: 66.0% to 68.4% on 895 questions over unseen databases, compared in the same session ([adapter](https://huggingface.co/bhargavis/duckdb-text2sql-qwen3.5-0.8b-grpo))

#### Open source

Contributor to [Apache Airflow](https://github.com/apache/airflow), where I work on the SQL operators and data-quality checks, and to [Ibis](https://github.com/ibis-project/ibis), with five merged pull requests, mostly SQL compilation and backend correctness. I also have an open pull request in [Polars](https://github.com/pola-rs/polars).

**Airflow**

- [NULL metrics in `SQLIntervalCheckOperator`](https://github.com/apache/airflow/pull/78944) (merged): the check now fails cleanly when a metric is NULL. The same fix for [threshold checks](https://github.com/apache/airflow/pull/78322) is in review, and I wrote up the [inconsistent NULL handling across the check operators](https://github.com/apache/airflow/issues/79099).
- [SQLAlchemy statements in `SQLExecuteQueryOperator`](https://github.com/apache/airflow/pull/78249) (in review): pass a `select()` with bound parameters directly instead of a SQL string.

**Ibis**

- [Sample vs population standard deviation on MSSQL and Oracle](https://github.com/ibis-project/ibis/pull/12161): `STDEV` in user SQL was silently compiled to the population version. Tested on every backend.
- [Multi-column `on` for `upsert()`](https://github.com/ibis-project/ibis/pull/12123): new API support across SQL backends.
- [Null elements in array results](https://github.com/ibis-project/ibis/pull/12122): arrays with nulls from PySpark over Spark Connect came back as floats with `NaN` instead of integers and nulls.

[All my upstream pull requests](https://github.com/search?q=is%3Apr+author%3AbhargaviHQ+-user%3AbhargaviHQ&type=pullrequests)

#### Other projects

- [**Flink OpenSky Vector Stream**](https://github.com/bhargaviHQ/flink-opensky-vector-stream): Flink and Kafka pipeline over live ADS-B flight data, with anomaly detection
- [**GDELT Vector Stream**](https://github.com/bhargaviHQ/gdelt-vector-stream): real-time geographic sentiment tracker over the GDELT knowledge graph, indexed in Pinecone
- [**Deep Dive Lakehouse**](https://github.com/bhargaviHQ/deep-dive-lakehouse): interactive demo of how partitioning, compression, pre-aggregation and star schemas change query performance
