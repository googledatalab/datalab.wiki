[Under construction]

As Datalab is moving out of BETA, the API surface has been reworked and polished into a new namespace package `google.datalab`. This page documents the notable differences between this new namespace and the old `datalab`, which is planned to be phased out.

It's worth mentioning that, while this plan is in motion, the old `datalab` namespace is still included in the Datalab environment for backward compatibility, in order to allow existing notebooks to run without modification. However, migrating to the new namespace is highly encouraged in order to make use of ongoing support and new features.

## BigQuery Changes
Datalab is moving to the new [BigQuery Standard SQL](https://cloud.google.com/bigquery/docs/reference/standard-sql/), which is compliant with the SQL 2011 standard. Legacy SQL BigQuery is no longer supported. Please refer to the BigQuery migration guide [here](https://cloud.google.com/bigquery/docs/reference/standard-sql/migrating-from-legacy-sql) to help you change your queries to the new standard.

* The magics `%sql` and `%bigquery` have been removed, their functionality merged into the new `%bq` magic, which allows you to execute queries, as well as declare Query objects, UDFs, and External Data Sources. See `%bq -h` for more details.