# Activities in data roles
1. Data sourcing strategy and tools
2. Data analysis:
  * Identifying dependent and independent variables, Correlation, regression, 
  * Backward elimination / forward elimination

# Notes & Definitions: 
* Data warehouse - a database where data from different sources is combined and formatted to be used for data analysis and reporting purposes. 
* ETL - Extract, Transform and Load. This is the process of getting source data into data warehouse. 
* Data lake - Coined by James Dixon (Co-founder Pentaho), lakes was the next evolution of Google's file system + Map Reduce system after Hadoop. Data lake is a unified platform for data ingestion, storage, transforming & processing, and consuming (access & retrieval).  
* Today Data lakes are available with Hadoop distributed file system (HDFS) for on-premise, or with the leading cloud providers like AWS S3, Azure and GCP. The data lake platform is a combination of 4 frameworks:
  * Ingest - Bringing data from various data sources in their raw formats and creating immutable copy of this data on the cloud. This is part of data integration. Example tools here include Kafka, Informatica, Talend, Amazon Glue, HVR
  * Processing - This is the layer where all the computing happens. This includes data quality check, transformation, preparing data correlation, aggregating, analyzing and applying ML models. Processing at large scale needs further division of layers. So processing is divided into data processing and orchestration. 
  * Processing is the core development framework that allows us to design and develop distributed computing applications. SPARK is the leading tool in this domain. 
  * Orchestration framework is responsible for preparing clusters, managing resources. There are 3 competitor tools here - Hadoob YARN, Kubernetes and APACHE Mesos. 
  * Storage - This is where the raw data is housed. There are cloud data buckets like AWS S3, Azure Blob and Google Cloud for this. 
  * Consumer - this is the last and most critical framework. Consumer applications will require the data for analysis, data science, reporting, streaming, etc. Data may be requested from here in REST API, file downloads, JDBC/OBDC drivers, etc. 
  * Apart from this, there are more activities that we need in order to set-up a data lake platform. These include - security & access control, scheduling and workflow management, data cataloguing and metadata, data lifecycle & governance, operations and monitoring.  

# Apache Spark
* Apache Spark is an open source analytics engine used for big data workloads. It can handle both batches as well as real-time analytics and data processing workloads. Apache Spark started in 2009 as a research project at the University of California, Berkeley. 
* Researchers were looking for a way to speed up processing jobs in [Hadoop](https://www.databricks.com/glossary/hadoop) systems. It is based on Hadoop [MapReduce](https://www.databricks.com/glossary/mapreduce) and it extends the MapReduce model to efficiently use it for more types of computations, which includes interactive queries and stream processing. 
* Spark provides native bindings for the Java, Scala, Python, and R programming languages.
* In addition, it includes several libraries to support build applications for machine learning [MLlib], stream processing [Spark Streaming], and graph processing [GraphX]. 
* Apache Spark consists of **Spark Core** and a set of libraries. Spark Core is the heart of Apache Spark and it is responsible for providing distributed task transmission, scheduling, and I/O functionality. The Spark Core engine uses the concept of a Resilient Distributed Dataset (RDD) as its basic data type. The RDD is designed so it will hide most of the computational complexity from its users.  
![image](https://user-images.githubusercontent.com/106875161/192378903-0faa0b14-9fb8-4021-88d7-e64b56dc831c.png)


* Data science is an interdisciplinary subject where one needs a combination of statistical analysis, computer science and domain expertise. 
* Fundamental packages and libraries: 
  * IPython and Jupyter - These packages provide the computational environment in which many Pythonusing data scientists work.
  * NumPy - This library provides the ndarray object for efficient storage and manipulation of
dense data arrays in Python.
  * Pandas - This library provides the DataFrame object for efficient storage and manipulation
of labeled/columnar data in Python.
  * Matplotlib - This library provides capabilities for a flexible range of data visualisations in
Python.
  * Scikit-Learn - This library provides efficient and clean Python implementations of the most
important and established machine learning algorithms.

# Python Data Science Books 
* https://media.indianpdf.com/visitors-uploaded/Python-Data-Science-Handbook-Jake-VanderPlas-indianpdf.com_-PDF-Book-Online-Download-Free.pdf 

# Snowflake - Data warehousing, ETL
* https://docs.snowflake.com/en/user-guide/data-load-transform.html#supported-functions 
* Pricing - depends on 2 factors: Storage (credits per TB per min of usage) and Computing Resources (servers per month, clusters can be added) 
* Database -> Schema -> stages (external (S3/GCP/Azure or internal)
* loading data - Copy from stages 

# Kafka - data streams queuing, storage and processing
* Topic name, Partition number, Partition offset number 
* https://github.com/LearningJournal/Apache-Kafka-For-Absolute-Beginners.git 

# Data Science Tutorials 
* TensorFlow, Keras, etc. (https://github.com/donnemartin/data-science-ipython-notebooks) 

# Machine Learning Resources

* Microsoft ML for beginners tutorial (https://github.com/microsoft/ML-For-Beginners) 
* Python implementations for ML (https://github.com/eriklindernoren/ML-From-Scratch) 
* Research papers by companies on DS & ML (https://github.com/eugeneyan/applied-ml)