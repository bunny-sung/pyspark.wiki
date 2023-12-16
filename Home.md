Official documentation:

* pyspark: https://spark.apache.org/docs/latest/api/python/getting_started/install.html
* spark: https://spark.apache.org/docs/2.2.0/rdd-programming-guide.html#overview




Delta table on AWS

* https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-format-delta-lake.html
* https://stackoverflow.com/questions/61769528/writing-delta-lake-to-aws-s3-without-databricks
* Why PySpark append and overwrite write operations are safer in Delta Lake than Parquet tables:
    * https://delta.io/blog/2022-11-01-pyspark-save-mode-append-overwrite-error/

How to write to s3 bucket:

* https://stackoverflow.com/questions/45869510/pyspark-save-dataframe-to-s3
* https://towardsai.net/p/programming/pyspark-aws-s3-read-write-operations

Partition:

* https://sparkbyexamples.com/spark/spark-partitioning-understanding/

Tips on speed optimization:

* https://community.databricks.com/t5/data-engineering/s3-write-to-bucket-best-performance-tips/td-p/4482

Parallel process:

* https://towardsdatascience.com/3-methods-for-parallelization-in-spark-6a1a4333b473
* https://medium.com/analytics-vidhya/boosting-apache-spark-application-by-running-multiple-parallel-jobs-25d13ee7d2a6

Some discussion on writing parallely on partition. Looks like a direction to go, but I still couldn't get it to work:

* https://community.databricks.com/t5/data-engineering/how-to-parallelly-merge-data-into-partitions-of-databricks-delta/td-p/12095