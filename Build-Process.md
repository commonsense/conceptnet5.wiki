Conceptnet 5 BuildProcess:

Conceptnet5 contains assertions from several different sources.  

1)The first step of the build process is to convert all of these sources into the conceptnet5 format.  Each individual source file has a python script that does this.  This first step outputs assertions in both a json format and a solr format.  The outputted files take the assertions from the raw data folder and place the json and solr formatted files in the data folder.  

2) The next step is to create the CSV versions of the data.  The CSV's are more compressed than the JSON files, with one assertion on each line.  There is a python script called flatten_json_to_csv in the scripts directory.  This creates CSV files in all of the data directories.  

3) 