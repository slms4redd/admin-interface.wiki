# GUI for managing ingestion Flows

## Overview

The objective of this proposal is to describe the functional requirements and a draft of the implementation of a set of new GUI features that must be added to the application in order to avoid the need for access to the Linux command line of the server in order to import and process import new data.

**Proposed By**

Damiano Giampaoli

**Proposal Type**

User Interface Improvements

**Assigned to release**

Next release

**State**

In Progress

**Links**

https://github.com/slms4redd/admin-interface/issues/24

https://github.com/slms4redd/admin-interface/issues/25


## Motivations

The SLMS platform provides a very basic GUI to the administrator user in order to run the data management flows.

Since the administrator have to login into the Server and move manually files, tail logs, perform upload with tools like scp the skills required to become a SLMS administrator are too much IT oriented.

The tasks needed are grouped in three sets:

1. **Improve the existing GUI facilities** for Reprocess and Publish flows Timeseries layers in order to be able to follow the status and read the logs of the flows execution.

2. **Configuration and Documentation of an FTP server** (Create default Users, define an upload standard location...) in the slms-cookbok. 

3. Implement an **Upload UI for the ingestion flows** for all the 4 different kind of ingestion flow.

## Implementation

#### 1) Improve the existing GUI facilities

Using the [GeoBatch REST interface](https://github.com/geosolutions-it/geobatch/blob/master/src/doc/source/developers/restinterface.rst) is possible to get the list of all the  flow runs (aka Consumers) and get their status and Log.

The **reprocess** and **publish** flows will have to show all the executing/executed instances in a related [Boostrap collapsible accordion](http://getbootstrap.com/javascript/#collapse-example-accordion) displaying all the consumers in a [Bootstrap Table](http://getbootstrap.com/css/#tables): The status will be displayed in a column of the table, another column will show a button that allows to open a [Bootstrap modal](http://getbootstrap.com/javascript/#modals-examples) showing the consumer log.

#### 2) Configuration and Documentation of an FTP server

The embedded Geobatch FTP server could be used, this imply that no FTP server must be deployed but since it's not used at the moment it must be [properly configured and a default user must be created](https://github.com/geosolutions-it/geobatch/blob/master/src/doc/source/basics/ftpUsage.rst). 

All these configurations must be handled with the chef slms-cookbook and 
the FTP user password should be configurable in the dna.json before run the cookbook.

#### 3) Upload UI for the ingestion flows

The admin must be able to upload the GeoTiff from FTP (in case the file is very big) or directly from the Admin GUI (HTTP) then the Ingestion flow should be started through the admin interface without manually copy any files in the GeoBatch watch dir.

The first step of the UI upload workflow will ask to the user to upload a file or select one already uploaded.
Once the user has selected/provided the data (a single geotif file or a zip which contains .shp .dbf .shx and .prj shapefile components) 

The second step consist in a form which ask for the metadata related to the data. 
This form of course will be different depending on the type of layer the user want to ingest.

The third step will ask for a confirmation of the inserted data and if the data inserted are confirmed the flow will be started.
Note that a simple call to the [runlocal](https://github.com/geosolutions-it/geobatch/blob/master/src/doc/source/developers/restinterface.rst#run-a-flow-providing-a-file-list) rest service isn't enough, depending on the flow must be executed a proper input must be created:

1. In case of a **Static vector layer** the content of the provided zip (the files which compose the shapefile) must be renamed as the layername which the user specified at step 2. Another (optional) check that could be useful is an alert that notify to the admin that a layer with the provided name already exist and that it will be overridden (Schema checks?)

2. In case of a **Static raster layer** ...Nothing special to specify here

3. In case of a **Timeseries layers**, both raster and vector, the input package must be created (see SLSM documentation for it)

This new GUI features must be implemented with statndrd Bootstrap components. Once the Ingestion flows are launched their execution must be controlled using the same facilities described at point 1

## Participants

-   Damiano Giampaoli
-   Alessio Alfonsetti
-   Stefano Giaccio