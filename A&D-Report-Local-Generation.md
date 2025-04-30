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

6.) There's a bug with running Kedro locally as environment variables defined in the local `globals.yaml` aren't found when kicking off Kedro jobs. So these values will have to be passed through the CLI command. 
```
hmda-etl-pipeline/conf/local/globals.yml
```

 
7. There are prerequisite data sets that need to exists before kicking off the Aggregate and disclosure report jobs. 

```
kedro run --runner=ThreadRunner --params=max_workers=6 --tags="2023_Filing_Season" --env=local  --to-outputs="reduced_lar_reports_parquet_2023"

kedro run --runner=ThreadRunner --params=max_workers=6 --tags="2023_Filing_Season" --env=local  --to-outputs="state_county_mapping_2023"

kedro run --runner=ThreadRunner --params=max_workers=6 --tags="2023_Filing_Season" --env=local  --to-outputs="institutions_flat_file_2023"

```

8. Execute the kedro command to generate aggregate reports : 


Params Explanation :
- **aggregate_reports_path_for_year_2023**=data/reports/aggregate/2023/aggregate_reports // output path for aggregate reports
- **disclosure_reports_path_for_year_2023**=data/reports/2023/disclosure_reports // output path for disclosure reports
- **report_2023**=2023 // value used to inject the {year} attributes throughout the yaml files. 
- **max_workers**=6 // max parallel piplines that can be created during kedro jobs. 
- **use_lei_list**=False // only process disclosure reports for LEIs found in the list
- **user_msa_list**=False // only process aggregate reports for MSA/MDs found in the list
- **skip_existing_reports**=False // if a A&D report already exists in the target path don't create a new report

```
Scripts: 
kedro  run --pipeline="aggregate_and_disclosure_reports" --params="aggregate_reports_path_for_year_2023=data/reports/aggregate/2023/aggregate_reports,disclosure_reports_path_for_year_2023=data/reports/2023/disclosure_reports,report_2023=2023,max_workers=6,use_lei_list=False,user_msa_list=False,skip_existing_reports=False"  --tags="2023_Filing_Season" --env=local --to-outputs="aggregate_reports_2023"


kedro  run --pipeline="aggregate_and_disclosure_reports" --params="aggregate_reports_path_for_year_2023=data/reports/aggregate/2023/aggregate_reports,disclosure_reports_path_for_year_2023=data/reports/2023/disclosure_reports,report_2023=2023,max_workers=6,use_lei_list=False,skip_existing_reports=False"  --tags="2023_Filing_Season" --env=local --to-outputs="disclosure_reports_2023"
```
