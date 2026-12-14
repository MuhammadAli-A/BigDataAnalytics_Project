# NYC Taxi Atlas | NYC Yellow Taxi Demand Analytics

**CS323L Big Data Analytics Lab · Track A: Smart Mobility · Air University, Multan Campus**

NYC Taxi Atlas analyzes January 2024 New York City Yellow Taxi trips to help plan taxi dispatch and staffing. It identifies busy pickup zones and hours, compares base fare, distance, and duration by pickup area, and shows how pickup patterns change between weekdays and weekends.

[Watch the group presentation](233510%20Group%20Presentation.mp4)

## Data and pipeline

The project uses the official January 2024 Yellow Taxi trip records and taxi zone lookup. The source contains **2,964,624 trip records**, and **2,829,955** remained after cleaning. The analysis uses recorded pickups as its measure of demand. [NYC Taxi and Limousine Commission trip record data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

| Stage | What it does |
| --- | --- |
| Ingestion and cleaning | HDFS stores the raw files. PySpark RDDs summarize data quality issues, and DataFrames validate, deduplicate, and enrich the trip records. |
| Batch analytics | Spark SQL and HiveQL query cleaned HDFS data. MongoDB stores summaries by pickup zone, date, and hour. |
| Machine learning | Spark MLlib evaluates hourly pickup forecasts against a prior-week baseline and uses K-Means to group zones by demand profile. |
| Streaming | Apache Kafka replays historical trips. Spark Structured Streaming uses an HDFS checkpoint to resume after a restart. |
| Dashboard | The offline Plotly dashboard has an interactive pickup-zone map, a zone and hour overview, side-by-side trip comparisons, and weekday and weekend profiles. A local server also provides an Auditor view with supporting evidence. |

## Results from the lab run

- **Forecasting:** The regression model averaged **450.2 pickups per hour** in absolute error on the held-out period. The same-hour prior-week baseline performed better at **270.8**.
- **Clustering:** Three pickup-zone demand profiles achieved a held-out silhouette score of **0.605**.
- **Streaming:** The checkpointed replay processed **400 unique trips** across two batches, with a restart between them.

## Run from the project package

This GitHub repository hosts the project overview and presentation. The commands below run from the extracted lab package, which contains the pipeline code and dashboard. Use Python 3.10+ and Docker with the Compose plugin and Linux containers.

```sh
docker compose -f code/compose.yaml build lab
python code/run_lab.py
```

Open the generated `dashboard/NYC_Taxi_Dashboard.html` in a browser for the offline dashboard. To use the local Viewer and Auditor accounts, run `python code/serve_atlas.py` and open `http://127.0.0.1:8765/`. The server prints the temporary credentials.

## Team

- Muhammad Ali (233510), group leader
- Muhammad Hassan (233516)
