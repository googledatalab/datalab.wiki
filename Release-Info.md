### 11/25/2015 - v0.5.20160208 - Beta update #2

New features: 

- TensorFlow included in Datalab container
- New sample: Machine Learning with TensorFlow and financial data. Existing deployments are currently _not_ automatically updated but you can copy the sample from https://github.com/GoogleCloudPlatform/datalab/tree/master/content/datalab/samples
- Simple controls for charts 
- Schema inference for nested tables

### 11/25/2015 - v0.5.20151125 - Beta update #1

New features: 

- BigQuery UDF support - Use JavaScript user-defined functions within SQL queries
- BigQuery federated data sources support - Use SQL to directly query structured data stored in Google  Cloud Storage

Updated Sample Notebooks:
- New sample notebooks have been added and existing ones have been updated.
- Instructions to update your copy of samples are outlined in datalab/readme.ipynb, but in short: **Please open the readme notebook, run it, and then commit the resulting changes to your repository**.

Bug fixes: 
- Security fix to prevent users with “viewer” permission from accessing Datalab. Cloud project members within the 'Viewer' group are no longer authorized. Only 'Editors' and 'Owners' are. All users will need to launch Datalab via https://datalab.cloud.google.com to access their Datalab instance at least once after updating, so their role can be validated.
- Issues related to lost data due to notebook sync issues have been addressed 
Commits that sometimes were attributed to an unknown user are now properly attributed to the signed in user.
- Notebooks saved as html will now show charts (charts may not be visible on github due to an underlying Google Charts issue)

Breaking change: 

In order to accommodate more options for BigQuery federated data sources, the following API was changed. See datalab/tutorials/BigQuery/Importing and Exporting Data.ipynb for an example

- Old:
```python
Table.load(source, mode='create', source_format='csv',
           csv_delimiter=',', csv_skip_header_rows=0, encoding='utf-8',
           quote='"', allow_quoted_newlines=False, allow_jagged_rows=False, 
           ignore_unknown_values=False, max_bad_records=0)
```
- New:
```python
options = CSVOptions(delimiter=',', skip_leading_rows=0, encoding='utf-8',
             quote='"', allow_quoted_newlines=False, allow_jagged_rows=False)

Table.load(source, mode='create', source_format='csv', csv_options=options,
           ignore_unknown_values=False, max_bad_records=0)
```

### 10/12/2015 - v0.5.20151012 - Beta
- First public release of Cloud Datalab (beta)
- Main features: Support for using SQL with BigQuery and Python for interactive data exploration, visualization and analysis.