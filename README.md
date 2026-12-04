### Bhargavi Sriram

Data engineer moving into ML engineering. Most of my work is about whether SQL and data stay correct across engines: fixing backend behaviour in [Ibis](https://github.com/ibis-project/ibis), and now building ML training data and evaluations that are checked by execution rather than by eye.

[Portfolio](https://bhargaviHQ.github.io) · [LinkedIn](https://www.linkedin.com/in/bhargavi-sriram/) · [Hugging Face](https://huggingface.co/bhargavis)

#### Now

[**duckdb-text2sql**](https://github.com/bhargaviHQ/huggingface-projects/tree/main/duckdb-text2sql): a small text-to-SQL model for DuckDB that is scored by running its SQL and comparing the result, not by matching text.

- Converted Spider from SQLite to DuckDB and kept only the queries that return the same rows on both engines: [6,195 verified training examples](https://huggingface.co/datasets/bhargavis/spider-duckdb)
- Generated [DuckDB-specific examples](https://huggingface.co/datasets/bhargavis/duckdb-text2sql-synth) (list and struct columns, `QUALIFY`, lambdas), each checked against a second, independently written query
- Fine-tuned Qwen3.5-0.8B with LoRA: execution accuracy on unseen databases went from 33% to 67%, and on hand-written questions from 30% to 60%. Error analysis of the first run drove data changes for the second, which took hard questions from 1 of 13 to 6 of 13
- Next: reinforcement learning with execution rewards ([roadmap](https://github.com/bhargaviHQ/huggingface-projects/blob/main/duckdb-text2sql/ROADMAP.md))

#### Open source

Five merged pull requests in [Ibis](https://github.com/ibis-project/ibis), mostly SQL compilation and backend correctness, and open ones in Ibis and [Polars](https://github.com/pola-rs/polars). A few I learned the most from:

- [Sample vs population standard deviation on MSSQL and Oracle](https://github.com/ibis-project/ibis/pull/12161): `STDEV` in user SQL was silently compiled to the population version. Tested on every backend.
- [Multi-column `on` for `upsert()`](https://github.com/ibis-project/ibis/pull/12123): new API support across SQL backends.
- [Null elements in array results](https://github.com/ibis-project/ibis/pull/12122): arrays with nulls from PySpark over Spark Connect came back as floats with `NaN` instead of integers and nulls.

[All my upstream pull requests](https://github.com/search?q=is%3Apr+author%3AbhargaviHQ+-user%3AbhargaviHQ&type=pullrequests)

#### Other projects

- [**Flink OpenSky Vector Stream**](https://github.com/bhargaviHQ/flink-opensky-vector-stream): Flink and Kafka pipeline over live ADS-B flight data, with anomaly detection
- [**GDELT Vector Stream**](https://github.com/bhargaviHQ/gdelt-vector-stream): real-time geographic sentiment tracker over the GDELT knowledge graph, indexed in Pinecone
- [**Deep Dive Lakehouse**](https://github.com/bhargaviHQ/deep-dive-lakehouse): interactive demo of how partitioning, compression, pre-aggregation and star schemas change query performance
