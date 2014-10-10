You can download the data in ConceptNet 5 from http://conceptnet5.media.mit.edu/downloads/current/. The files are TAR archives compressed with bzip2 for efficient use of disk space.

The following files are included:

* **conceptnet5_flat_json_5.3.tar.bz2**: A directory of .json files, split by dataset. Each line of each file is a JSON object containing the complete representation of an assertion.
* **conceptnet5_flat_csv_5.3.tar.bz2**: A single .csv file with one row per assertion, containing the following tab-separated fields: **uri**, **rel**, **start**, **end**, **context**, **weight**, **sources**, **id**, **dataset**, **surfaceText**.
* **conceptnet5_db_5.3.tar.bz2**: a pre-built SQLite DB that indexes ConceptNet by its concepts. This DB can be used by the `conceptnet5.query` module.
* **conceptnet5_vector_space_5.3.tar.bz2**: Numerical data to use with [assoc-space](https://github.com/LuminosoInsight/assoc-space), to measure the semantic relatedness of concepts.
