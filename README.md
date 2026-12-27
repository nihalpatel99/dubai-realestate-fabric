# dubai-realestate-fabric

demo: https://drive.google.com/file/d/1kHD9NI1oLfty_Y2gsxYYpQnhQoGIe0BJ/view?usp=sharing
Layer	Lakehouse	What happens
Bronze	lh_bronze	Loads the CSV unchanged, with every column as text, plus the source file, ingestion time and load date
Silver	lh_silver	Sets data types, removes duplicates, validates rows, quarantines failures and merges the rest
Gold	lh_gold	Builds one fact table and five dimensions, then runs integrity checks
Results
Measure	Value
Rows loaded to Bronze	917,649
Valid rows in Silver	917,577 (99.99%)
Rows quarantined	72, all for a bad date and none of them sales
Duplicate transaction IDs	0
Rows in the Gold fact table	917,577
Sales	700,616
Sales used for price comparison	552,687
Findings

These describe the extract, not the full Dubai market. See Limitations.

Prices rose about 83% from 2020 to 2025. The median went from AED 9,888 to AED 18,143 per sqm.
They had slipped before that. The median fell about 11% between 2018 and 2020.
Growth looks slower in 2026. The median is about 1% above 2025, with data up to 21 December.
Year	Median price per sqm (AED)
2018	11,165
2020	9,888
2022	13,970
2024	16,686
2025	18,143
2026 (partial)	18,379
Data model

fact_transactions has one row per registered transaction.

Table	Contents	Joined on
dim_date	Year, quarter, month	date_key
dim_area	Area name in English and Arabic	area_key
dim_property	Type, subtype, usage, rooms	property_key
dim_transaction_type	Group, procedure, registration type	transaction_type_key
dim_project	Project and master project	project_key

Every relationship is one-to-many and single direction. Missing values in area, property, transaction type and project point to an "Unknown" row with key -1. etl_log records the row counts for each run.

Design decisions
Bronze keeps everything as text. A format change in the source can't break the load, and the original values stay available.
Bad rows are quarantined, not deleted. Each one is stored with the reason it was rejected.
Reruns are designed not to create duplicates. Bronze replaces only the matching load date. Silver uses MERGE on transaction_id with a row hash, so only new or changed rows are written.
Price rules apply to sales only. Gifts and mortgages don't have a market price, so they aren't rejected for lacking one.
Price comparison uses residential units and villas. Land sells on plot size and whole buildings sell in bulk. The top and bottom 1% are also excluded for each year, property type and registration type.
Medians, not averages. A few very expensive sales would distort an average.
Derived columns are built in Gold. This keeps the Direct Lake model simple.
Checks in the Gold notebook

The notebook stops with an error if any of these fail:

The fact table and Silver have different row counts
transaction_id is not unique
Total transaction value differs between Silver and Gold
A dimension key is duplicated
A fact row has no matching dimension row
No rows are usable for price comparison
Repository
notebooks/
  01_bronze_dld_transactions_v2.ipynb
  02_silver_dld_transactions_v2.ipynb
  03_gold_star_schema_v2.ipynb
README.md

The data file is not included because of its size.

How to run it
Create a Fabric workspace with three schema-enabled lakehouses: lh_bronze, lh_silver and lh_gold.
Upload the DLD transactions CSV to Files in lh_bronze. Keep the date in the file name.
Import the notebooks. In each parameter cell, set load_date to the date in the file name and replace the workspace name with your own.
Run 01, 02 and 03 in order. On a small capacity, stop each Spark session before starting the next.
Create a semantic model from lh_gold and add the relationships listed above.
Main measures
dax
Sales in Extract =
CALCULATE ( COUNTROWS ( fact_transactions ), fact_transactions[is_sale] = TRUE () )

Median Price per sqm =
CALCULATE ( MEDIAN ( fact_transactions[price_per_sqm] ), fact_transactions[is_price_comparable] = TRUE () )

Median Price YoY % =
VAR PriorYear = CALCULATE ( [Median Price per sqm], SAMEPERIODLASTYEAR ( dim_date[date] ) )
RETURN DIVIDE ( [Median Price per sqm] - PriorYear, PriorYear )
Limitations
Partial data. This uses one part of the DLD export, which covers about half of all registered sales. Total sales counts and values are not market figures. How the export was split is not documented, so the medians may differ from the full market.
The mix of homes changes. Medians aren't adjusted for which homes sold each year, so part of any change may come from the mix and not from prices.
Early years are thin. The report starts at 2008 because earlier years have few sales.
2026 is incomplete. The extract is dated 21 December 2026.
Next steps
Orchestrate the three notebooks with a scheduled Data Factory pipeline
Load the remaining part of the export
Add rental contracts to estimate rental yield by area
Data source

Dubai Land Department open data, transactions export dated 21 December 2026. This is an independent portfolio project and is not affiliated with or endorsed by the Dubai Land Department.
