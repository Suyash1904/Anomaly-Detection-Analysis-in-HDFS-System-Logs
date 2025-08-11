Big Data Pipeline to detect Anomaly in HDFS Logs

Project Overview

Although this project deploys an end-to-end big data pipeline that runs automated anomaly detection on Hadoop Distributed File System (HDFS) logs, the services deployed are not the primary focus of the project and, instead, are merely added to the big data pipeline. Its solution runs on the Microsoft Azure cloud service entirely and uses a modern and scalable architecture to ingest, process, analyze and display large volumes of log data.

The end game is to move to more proactive, data driven ways of monitoring systems that would be able to forecast system failures and prevent their escalation using machine learning.

Dataset
To carry out the task, the HDFS_v1 dataset provided in the open Loghub repository is used.

Ostensibly, sometimes they can be found at Loghub on GitHub.

Size: More than 11 million semi-structured records of logs.

Main Advantage:The data set contains a ground-truth anomaly_label.csv file with a label of either Normal or Anomaly per unique data block (block_id). This was necessary to prepare and properly test the oversighted machine learning model.

System & Technology Architecture

The pipeline was created on a contemporary cloud-native architecture:

Data Ingestion: Azure Blobs

Distributed Processing: Data bricks (Apache Spark)

Azure Database for PostgreSQL is the type of database storage.

Visualization & Reporting: Microsoft Power BI

Databricks Jobs Automation

It will sequentially pass the data through storage, Blob to Databricks notebook, for processing and analysis to PostgreSQL database and lastly displaying this data in a Power BI dashboard.

Manufacturing Process How to Run the Pipeline
To recreate this project, here is what you will have to do:

Azure Setup:

Deploy the required Azure resources: an Azure Storage Account, an Azure Databricks workspace and an Azure Database for PostgreSQL server.

Data Ingestion:

Put HDFS.log.log and anomaly_label.csv.csv in your container in the Azure Storage Account.

Databricks Configuration:

Copy the notebook HDFS Analysis - DISS CA2.ipynb to your Databricks workspace.

In cell one, replace the storage account details.

In the cells that save to PostgreSQL, update the sql password.


Notebook:

Run in a sequential manner the notebook cells. The notebook is organized into markdown headings that indicate each step; setup, parsing and final model training and results storage.

Automation:

Within the Databricks workspace, a new Job can be created that we point towards the project notebook to automate the whole pipeline under Workflow tab.

Analyses Performed

There are four different analyses carried out in the Spark environment and forming part of the project:

Log Parsing and Structuring: Parsed the raw and jumbled up log files into organized form by retrieving the unique block_id in every log line.

Exploratory Analysis of Anomaly Signatures: Discovered anomaly signatures of which a signature was made up of so-called red flag software components, which were much busier during the system errors than during normal activities.

Log Level Analysis by Outcome: Demonstrated that the percentage of WARN output messages not only rise during a system failure but also to such an extent that it becomes another diagnostic indicator.

Deep Learning with Textual Features: Trained a Random Forest model with TF-IDF to determine suspicious keywords and patterns within the text of the log and was able to predict system failure, with a very high accuracy.