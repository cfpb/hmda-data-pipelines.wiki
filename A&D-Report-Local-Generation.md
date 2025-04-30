1.) Follow the directions outline [here](https://github.com/cfpb/hmda-data-pipelines?tab=readme-ov-file#kedro-environments) to get a local python evnrionment setup with kedro. 

2.) While still in the root of the hmda-data-pipeline repository there are libraries that may need to be installed in addition to the list provided in the `requirements.txt` list 

```
pip install parquet
pip install parquet-tools
```

3. When generating a subset of the A&D reports , the kedro scripts reference a list of LEIs and MSA/MDs to target. Whether or not these lists are used in your operations. They still need to exists for these kedro operations to function localy. 

```
hmda-etl-pipeline/data/reports/aggregate/2023/lei_list.csv
hmda-etl-pipeline/data/reports/aggregate/2023/msa_list.csv
hmda-etl-pipeline/data/reports/disclosure/2023/lei_list.csv
```

4. Declaring local SQL and S3 credentials. 


_**NOTE: If the SQL connection info has special characters (i.e. passwords) they'll need to be HTML escaped for use in Kedro.**_
```
PATH:
hmda-etl-pipeline/conf/base/credentials.yaml

CONTENTS:

dev_pg_readonly:
  con: "postgresql+psycopg2://<USER>:<PASS>@<HOST>/<DATABASE>" 
local_pg_readonly:
  con: "postgresql+psycopg2://<USER>:<PASS>@<HOST>/<DATABASE>" 
prod_pg_readonly:
  con: "postgresql+psycopg2://<USER>:<PASS>@<HOST>/<DATABASE>"  
s3-bucket-1:
  client_kwargs:
    aws_access_key_id: <NA>
    aws_secret_access_key: <NA>
```


5. Declaring SQL Tables and File Output Paths

```
Config that defines the output file types and paths for A&D reports and the references paths for the LEI and MSA/MD CSV files: 
hmda-etl-pipeline/conf/base/catalogs/aggregate_and_disclosure_reports.yaml

Config that defines the HMDA LAR/TS/Panel data generation output path and data type ( CSV/ PARQUET /TEXT) :
hmda-etl-pipeline/conf/base/catalogs/data_publisher.yaml

Config that defines which SQL tables get referenced during data generation : 
hmda-etl-pipeline/conf/base/catalogs/production_postgres.yaml

Example :
pg_cbsa_county_name_{year}:
  type: pandas.SQLQueryDataset.  
  sql: "SELECT * FROM hmda_user.cbsa_county_name;"
  credentials: dev_pg_readonly // VALUE DEFINED VIA credentials.yaml
  metadata:
    kedro-viz:
      layer: Dev Postgres
```


4. There are prerequisite data sets that need to exists 