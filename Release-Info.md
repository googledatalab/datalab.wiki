# Upgrading

Did you get here from the release notification and just want to know how to upgrade?

## Upgrading from a Beta install (any version prior to 20170308)

Follow [the quickstart instructions](https://cloud.google.com/datalab/docs/quickstarts) to create
a new instance using the `datalab create` command.

Then, in your previous Datalab instance, run the following code cell to copy your data to the new instance (change 'instance_name' to be the name of your new instance):

```
%%bash
gcloud compute copy-files \
  /content/datalab \
  datalab@instance_name:/mnt/disks/datalab-pd/datalab
```

Once you have confirmed that all of your data has been successfully copied to the new instance, you can shut down your old instance.

Note that with the GA release we no longer support running with a kernel-gateway as a backend.

## Upgrading a GA (version 20170308 or later) instance of Datalab to a new version

If you [created a Datalab instance using the `datalab` tool](https://cloud.google.com/datalab/docs/quickstarts/quickstart-cli), then run the following commands to recreate your VM with the newer image (while keeping the same persistent disk):

```shell
datalab delete --keep-disk ${VM-Name}
datalab create ${VM-Name}
```

Details about what has changed in each release are below.

### 4/6/2017 - v1.1.20170406
Please check the release notes on the [releases page](https://github.com/googledatalab/datalab/releases/tag/v1.1.0)

### 3/8/2017 - v1.0.0 - Generally Available

Google Cloud Datalab is now Generally Available for production use! It features:

- Easy to set up in Google Cloud Platform using the Command Line Interface (CLI)
 commands in Cloud SDK (https://cloud.google.com/datalab/docs/quickstarts). No need for local Docker.

- Two machine learning toolbox solutions (https://github.com/googledatalab/pydatalab/tree/master/solutionbox) (structured data and image classification) and various supporting libraries(https://github.com/googledatalab/pydatalab/tree/master/google/datalab/ml) which provides end-to-end and scalable machine learning solutions.

- A set of new improved BigQuery APIs under namespace “google.datalab” and commands.

- Cell-level menu for ease of use. Cleaner styling and layout.

- Notebook backup to GCS. Streamlined git repo creation and commit workflow.

- New notebooks showing APIs and commands of Storage, BigQuery, and Machine Learning.

With this release, the following things have been deprecated:

- The mode of running Datalab against a kernel gateway. Instead, use the `datalab create` command to create instances.

- The "datalab.*" APIs. Instead, use the "google.datalab" APIs

Special thanks to all the contributors!


### 2/24/2017 - v0.5.20170224 - Beta update #17

New Features:

1. [Datalab CLI improvements](https://github.com/googledatalab/datalab/pull/1167). 
Other Pull Requests: https://github.com/googledatalab/datalab/pull/ + #1167,#1171,#1173,#1175,#1178,#1168,#1183,#1187,#1188,#1193,#1194,#1196,#1198,#1202,#1212,#1216
2. [TensorFlow version Upgrade to 1.0](https://github.com/googledatalab/datalab/pull/1200)

Bug fixes:

1. [Fix project_id from `gcloud config` in py3](https://github.com/googledatalab/pydatalab/pull/194)
2. [Use http Keep-Alive, else BigQuery queries are ~seconds slower than necessary](https://github.com/googledatalab/pydatalab/pull/195)
3. [Replace 127.0.0.1's with localhost to support IPv6-only machines](https://github.com/googledatalab/datalab/pull/1190)

### 2/2/2017 - v0.5.20170202 - Pre-GA preview release

*This is a new, non-default release with breaking changes. This will evolve into GA in the coming weeks*

**How to get it:**

1. Prerequisite: a client machine with gcloud installed and up-to-date. A cloud project with billing and GCE API enabled. See below for Google Cloud Shell.

2. Install [Datalab CLI] (https://cloud.google.com/datalab/docs/quickstarts/quickstart-cli)

    `gcloud components install datalab`

3. Make sure that you have set project and zone in gcloud configuration. If not, you can set the values as follows:

   `gcloud config set project <project-id>`

   `gcloud config set compute/zone <selected-zone>`

**How to use it:**

Run the following `datalab create` command to deploy Datalab to a GCE instance in your cloud project.

An explicit image name is used only for the preview. Without that, you will get the mainline beta version.

Charges for GCE VM will apply until you explicitly stop or delete the VM.

The VM instance name is the name you would like to see in Cloud Console. It must start with a lowercase letter. You can create as many instances with distinct names as you like. But each VM is meant for a single user.

1. If you are not using Google Cloud Shell, run the following command:

    `datalab create --image-name gcr.io/cloud-datalab/datalab:v1-pre-ga <vm-instance-name>`

   Then navigate to 'localhost:8081' to connect to the newly deployed Datalab instance.

2. If you are using Google Cloud Shell, run the following command: 

    `datalab create --no-launch-browser --image-name gcr.io/cloud-datalab/datalab:v1-pre-ga <vm-instance-name>`

    Once the instance is successfully created, use the web-preview feature of Cloud Shell to open port 8081.

**Caveats:**

1. This is a non-mainline, alpha release for those who want to understand the direction of GA. Datalab deployed to GCE VM via CLI is going to be the primary and supported option. Those developing Datalab may use the local option but it will not be officially supported by Google Cloud Support.

2. TensorFlow version changed to 0.12 - contains breaking changes. Please excuse the "under construction" Machine Learning tutorials while update is in progress.

2. PyDatalab libraries are not yet at GA version and do not cover planned breaking changes to take them to a stable version. In particular, work for ensuring full support for standard SQL in BigQuery and for an up-level experience with CloudML is in progress.


### 1/27/2017 - v0.5.20170127 - Beta update #16

New Features:

1. [CLI option to enable automatic backups](https://github.com/googledatalab/datalab/pull/1121)
2. [Automatically detect if websockets need to be proxied](https://github.com/googledatalab/datalab/pull/1120)
3. [Support configuring user git email address for ungit](https://github.com/googledatalab/datalab/pull/1128)
4. [Automatic integration with Google Cloud Source Repositories](https://github.com/googledatalab/datalab/pull/1132)
5. [Option to shutdown VM from Datalab UI](https://github.com/googledatalab/datalab/pull/1130)
6. [Added test framework using travis](https://github.com/googledatalab/datalab/pull/1115)
7. [Use VM zone and name instead of ID for backups](https://github.com/googledatalab/datalab/pull/1137)
8. [Restart SSH tunnel if it dies](https://github.com/googledatalab/datalab/pull/1148)
9. [Upgrade to ungit 1.1.0](https://github.com/googledatalab/datalab/pull/1150)

Bug fixes:

1. [Remove duplicate mount command from startup script](https://github.com/googledatalab/datalab/pull/1124)
2. [Pop cell mini toolbar upward if there's not enough space downward](https://github.com/googledatalab/datalab/pull/1127)
3. [Dark theme fixes](https://github.com/googledatalab/datalab/pull/1133)
4. [Fix a bug when Datalab won't start if metadata server is down](https://github.com/googledatalab/datalab/pull/1147)
5. [Increase the size of the default VM boot disk](https://github.com/googledatalab/datalab/pull/1153)
6. [Clean up backup tar ball to reclaim space](https://github.com/googledatalab/datalab/pull/1152)
7. [Explicitly configure gcloud to use the test project in release validation tests](https://github.com/googledatalab/datalab/pull/1154)

### 1/10/2017 - v0.5.20170110 - Beta update #15

This release includes the changes from the previous two releases that were rolled back, along with fixes for the bugs that triggered those rollbacks.

The only visible changes you should see with this release are in the notebook extensions Datalab provides:

1. [Add the ability to set a default SQL dialect](https://github.com/googledatalab/pydatalab/pull/94)
2. [Fix for an issue when combining %%chart with UDF queries](https://github.com/googledatalab/pydatalab/pull/116) 

### 12/10/2016 - v0.5.20161210 - Beta update #14
*Fully Rolledback*: This release has been rolled back to the previous release (Beta update #12) due to an issue where the Datalab frontend could not communicate with kernel gateways.

That bug was reported and is being tracked [here](https://github.com/googledatalab/datalab/issues/1083)

### 12/09/2016 - v0.5.20161209 - Beta update #13
*Fully Rolledback*: This release has been rolled back to the previous release due to an issue that caused Datalab to redirect to login and give a 404. We will try another release once the root cause has been found and fixed.

The tracking bug for the issue is [here](https://github.com/googledatalab/datalab/issues/1073)

### 11/15/2016 - v0.5.20161115 - Beta update #12

New Features:

- [Added ungit integration inside Datalab](https://github.com/googledatalab/datalab/pull/1047)
- [Enabled ipywdigets](https://github.com/googledatalab/datalab/pull/1022)
- [Reduced docker image size](https://github.com/googledatalab/datalab/pull/1034)
- [Added MathJax by default to all notebooks](https://github.com/googledatalab/datalab/pull/1036)
- [Added a dropdown menu for code cells to collapse, hide code, run and clear output](https://github.com/googledatalab/datalab/pull/1037)
- [Support running Datalab from a custom root directory](https://github.com/googledatalab/datalab/pull/1046)

Bug fixes:

- [Fixed a bug where Datalab wouldn't start if Github.com is unreachable or there's no Internet connection](https://github.com/googledatalab/datalab/pull/1031)
- [Clear the complete marks from code cells when kernel is restarted](https://github.com/googledatalab/datalab/pull/1032)
- [Fail the build script when one build step exits with non-zero](https://github.com/googledatalab/datalab/pull/1038)
- [Fixed navigation links](https://github.com/googledatalab/datalab/pull/1040)

### 11/2/2016 - v0.5.20161102 - Beta update #11

*Fully Rolledback*: This release has been rolled back to the previous release due to [this issue](https://github.com/googledatalab/datalab/issues/1043). We will try another release once the root cause has been found and fixed.

New Features:

- [Enabled ipywdigets](https://github.com/googledatalab/datalab/pull/1022)
- [Reduced docker image size](https://github.com/googledatalab/datalab/pull/1034)
- [Added MathJax by default to all notebooks](https://github.com/googledatalab/datalab/pull/1036)
- [Added a dropdown menu for code cells to collapse, hide code, run and clear output](https://github.com/googledatalab/datalab/pull/1037)

Bug fixes:

- [Fixed a bug where Datalab wouldn't start if Github.com is unreachable or there's no Internet connection](https://github.com/googledatalab/datalab/pull/1031)
- [Clear the complete marks from code cells when kernel is restarted](https://github.com/googledatalab/datalab/pull/1032)
- [Fail the build script when one build step exits with non-zero](https://github.com/googledatalab/datalab/pull/1038)
- [Fixed navigation links](https://github.com/googledatalab/datalab/pull/1040)

### 10/13/2016 - v0.5.20161013 - Beta update #10

Bug fixes:

- [Removed references to keyboard shortcuts that were no longer supported](https://github.com/googledatalab/datalab/pull/1010)
- [Pagination issue with the output of %%sql cells](https://github.com/googledatalab/datalab/issues/1005)
- [The command palette was too hard to read in the dark theme](https://github.com/googledatalab/datalab/issues/1013)
- [Input text was too hard to read in the dark theme](https://github.com/googledatalab/datalab/issues/1008)
- [Added a link to the API docs](https://github.com/googledatalab/datalab/pull/1017)
- [There was a bug in the passing around of the 'delimiter' parameter for CSV handling](https://github.com/googledatalab/pydatalab/pull/83)
- [Performance fix for loading data into a paged table](https://github.com/googledatalab/pydatalab/pull/84)

### 10/06/2016 - v0.5.20161006 - Beta update #9

New features:

- Datalab will remember the last directory the user opened and use that as the default the next time it is opened.

Bug fixes:

- [The file name was not being displayed in the header bar](https://github.com/googledatalab/datalab/issues/998)
- [The link to the new version is hard to read in the dark theme](https://github.com/googledatalab/datalab/issues/1001)
- [Datalab commands are now registered as both line and cell magic](https://github.com/googledatalab/pydatalab/pull/80)
- [The new BigQuery types are now supported](https://github.com/googledatalab/pydatalab/pull/68)

### 9/29/2016 - v0.5.20160929 - Beta update #8

New features:

- Updated dataflow to version 0.4.2

### 9/28/2016 - v0.5.20160928 - Beta update #7

New features:

- ML Alpha Functionality

### 9/27/2016 - v0.5.20160927 - Beta update #6

New features:

- Cleaned up main tool bar with:
    - An easier to find "Sign In" button.
    - An indication of the current signed-in account.
    - The ability to select different themes.
- Support a web-based OAuth flow for running with a backend in Google Compute Engine.
- Turned on Jupyter's notebook notary feature.
- Reduced the amount of command line output for the `docker run` command.
- Assorted CSS fixes to make the UI more consistent.
- Removed an unnecessary level of nesting from the docs directory.

### 8/9/2016 - v0.5.20160809 - Beta update #5

New features:

- Greater flexibility and control over how Datalab runs. You can now run it on your own machine, and can (optionally) connect to a backend running on the Google Cloud Platform. You also now have full control over how your notebooks are managed. This version is a single user-version; i.e. each team member can run on their own machine or use their own VM. For more details, see [here](https://cloud.google.com/blog/big-data/2016/08/new-version-of-cloud-datalab-jupyter-meets-tensorflow-cloud-meets-local-deployment)

_Please note that the older, AppEngine Flex (formerly Managed VM) based versions of Datalab will soon be deprecated. **So we urge you to upgrade to this version as soon as possible.**_

### 7/11/2016 - v0.5.20160711 - Beta update #4

New features: 

- Fixed an issue where the system could become stuck for a specific user if the file system operations to create the local copy of their workspace failed ([#904](https://github.com/GoogleCloudPlatform/datalab/pull/904)).

### 7/7/2016 - v0.5.20160707 - Beta update #3

New features: 

- TensorFlow updated to version 0.7.1
- gcloud updated to version 106.0.0
- Fix for issue [#884](https://github.com/GoogleCloudPlatform/datalab/issues/884), where requests might be routed to the wrong Jupyter server.
- Fixed an issue where deployments would fail if the project name contained the word "project" ([#858](https://github.com/GoogleCloudPlatform/datalab/pull/858))
- Fixed another deployment issue when the 'datalab' branch has deleted ([#788](https://github.com/GoogleCloudPlatform/datalab/pull/788))

### 2/8/2016 - v0.5.20160208 - Beta update #2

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