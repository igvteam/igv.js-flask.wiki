# UCSC Service

Use the UCSC Service to make queries to the UCSC MySQL database.

To use the alignment service, you must enable it by setting `ENABLE_UCSC_SERVICE = True` in _config.py. You must also install MySQL-python using `pip install MySQL-python`. If installation fails due to a 'mysql_config not found error', try adding the mysql bin folder to your $PATH. On mac/linux, this would be `export PATH=${PATH}:/usr/local/mysql/bin/`.

Go to /ucsc and specify the required parameters in order to make a query. The required parameters are:
* db: the database to query
* table: the table to query
* genomic_range: the genomic range used for the query; for smaller tables this may be just a chromosome (eg. chr1) but for a larger table, a region must also be specified (eg. chr1:1000-2000)

Examples:
Assuming the server is being run on localhost:5000, here are what some calls would look like:  
* localhost:5000/ucsc?db=hg19&table=knownGene&genomic_range=chr21
* localhost:5000/ucsc?db=hg19&table=snp141&genomic_range=chr1:100000-101000