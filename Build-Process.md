Conceptnet 5 BuildProcess:

This document describes the process of taking all the assertions from Conceptnet5's different sources and converting them to a common format, aggregating them, packaging them, and placing them in the correct location for download.  Currently each source has its own directory containing a folder called raw_data and a folder called data, and a makefile and script.  The raw_data file contains all the information from that data source in its own format. After it is build, the data folder will contain all the conceptnet5 data from that source, in json, solr_json, and csv format.  The main directory also have a folder called data, this contains the core, which is an aggregated version of all the smaller csv files. 

**How to run any of these steps:**

All of these commands are found in the make file and can be run by running make _whatever_.  But some of these steps can take up to several hours.  If you do not want to stay connected for several hours, then use make_runner.sh.  This script will run any of the make commands using nohup so that you can terminate your ssh connection and the process will continue to run.  An example usage would be:

./make_runner.sh all

Steps:

**Makefile command:  make data_sources**

1)The first step of the build process is to convert all of these sources into the conceptnet5 format.  Each individual source file has a python script that does this.  This first step outputs assertions in both a json format and a solr format.  The outputted files take the assertions from the raw data folders and place the json and solr formatted files in the data folders.  

2) The next step is to create the CSV versions of the data.  The CSV's are more compressed than the JSON files, with one assertion on each line.  There is a python script called flatten_json_to_csv in the scripts directory.  This creates CSV files in all of the data directories.  

**Makefile command:  make core**

3) After we hace created all of the flat_json, solr_json, and csv files, we now build the core.  The core is the concatenation of all the individual csv files, with aggregated weights.  So this takes all of the csv files and appends them to one big file. But if for example the assertion "Dog isA Mammal" is seen 50 times, from several different csvs, it will only appear once in the core, but with a weight equal to the sum off the weights from all those individual entries.  So if we saw it 50x each with a weight of 1, the core would have it once with a weight of 50.  

This process is handled by the flat_assertions.py script.  

**Makefile command:  make package_all**

4) The next step is to package up all the created files.  I create a folder called conceptnet5_output_(Date), then I place inside of this folder, 3 tar.bz2's one for the solr data, one for the json data, and another for the .csv data.  I also create an Md5checksum at this point, so that other people, when downloading the data can verify that it has downloaded correctly.

!!!!

The above steps are all handled by make all at the moment.  The steps below exist in the make file, but are not run when make all is run, and must be run separately.
!!!!

**Makefile command:  make export_output_for_download**

5) Post data to be available for download.  I copy over the entire conceptnet5_output_(Date) folder to:
@salmon:/var/www/conceptnet5/downloads$ 


**Makefile command:  make clear_solr_***

6) Clears out the data currently in the given solr index so that it can be replaced with the data from the new build.
These sites were good references for solr commands
http://wiki.apache.org/solr/FAQ#How_can_I_delete_all_documents_from_my_index.3F
http://wiki.apache.org/solr/UpdateXmlMessages#Updating_a_Data_Record_via_curl


**Makefile command:  make upload_solr_***

7) Uploads the new solr build files to the given solr index.  Make sure that the old solr index is cleared out first. 


**Makefile command:  make repopulate_solr**

This runs all of the make clear_solr_* and make upload_solr_* commands
