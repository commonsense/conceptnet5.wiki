You can download the data in ConceptNet 5 from http://conceptnet5.media.mit.edu/downloads/current/. The files are TAR archives compressed with bzip2 for efficient use of disk space.

The following files are included:

* **conceptnet...-flat-json.tar.bz2**: A directory of .json files, split by dataset. Each line of each file is a JSON object containing the complete representation of an edge.
* **conceptnet...-solr-json.tar.bz2**: A directory of .json files, split by dataset. Each file contains a single JSON structure that can be imported into Apache Solr.
* **conceptnet....csv.bz2**: A single .csv file with one row per edge, containing the following tab-separated [[fields]]: **uri**, **rel**, **start**, **end**, **context**, **weight**, **sources**, **id**, **dataset**, **surfaceText**.
* **md5sum.txt**: a list of the MD5 sums of the files, so you can verify that they were downloaded correctly (and that we uploaded them correctly).