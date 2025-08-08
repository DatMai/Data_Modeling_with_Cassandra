# 🎵 Project: Data Modeling with Apache Cassandra – Sparkify

## 📌 Introduction
A music streaming startup, **Sparkify**, is collecting data on songs and user activity in their app. The analytics team wants to understand **what songs users are listening to**.  
Currently, the data exists only as multiple CSV files containing user activity logs, making it hard to query directly.

Your task as a **Data Engineer** is to:
- Design and build an **Apache Cassandra** database.
- Model the data to answer specific analytical questions.
- Implement an **ETL pipeline** to load the data into Cassandra for querying.

---

## 🎯 Project Objectives
- **Model** the data to allow efficient queries on user listening behavior.
- **Create** Apache Cassandra tables based on the analysis requirements.
- **Build** an ETL pipeline in Python to:
  - Process raw CSV files into a streamlined format.
  - Insert records into the appropriate Cassandra tables.
- **Validate** the database by running example queries provided by the Sparkify analytics team.

---

## 📂 Project Overview
- **Data Source**: CSV logs of user activity and song data.
- **Database**: Apache Cassandra (NoSQL, distributed, column-oriented database).
- **Pipeline**: Python ETL script to:
  1. Extract raw data from multiple CSV files.
  2. Transform into a structured format for queries.
  3. Load into Cassandra tables.

---

## 🛠 Tools & Technologies
- **Apache Cassandra** – NoSQL database for handling large-scale, distributed datasets.
- **Python** – Data processing and ETL scripting.
- **Pandas** – Data transformation and cleanup.
- **CQL (Cassandra Query Language)** – Table creation and querying.

---

## 📊 ETL Workflow
1. **Data Extraction**  
   Read multiple CSV files containing event logs.

2. **Data Transformation**  
   - Combine into a single, processed dataset.
   - Select only relevant fields for each query requirement.

3. **Data Loading**  
   - Create keyspace and tables in Cassandra.
   - Insert records into the corresponding tables.

4. **Validation**  
   Run provided analytical queries to ensure correct results.

---

## 📜 Example Queries
The database supports queries such as:
- **What songs were listened to by a specific user in a specific session?**
- **What user listened to what song at what time?**
- **What are the most popular songs in a given location?**

---

## ✅ Deliverables
- `etl.py` – ETL pipeline script.
- `cql_queries.py` – Cassandra table creation & query definitions.
- `event_datafile_new.csv` – Streamlined dataset for insertion.
- README.md – Project documentation.

---
