# UCSC Service
_**NOTE: This is a work in progress, not complete.**_

Use the UCSC Service to make queries to the UCSC MySQL database.

To use the UCSC service, you must enable it by setting `ENABLE_UCSC_SERVICE = True` in _config.py. You must also install MySQL-python using 

`pip install mysql-connector==2.1.4`. 

Go to /ucsc and specify the required parameters in order to make a query. The required parameters are:
* db: the database to query
* table: the table to query
* chr: the chromosome
* start: genomic start position
* end: genomic end position

Examples:
Assuming the server is being run on localhost:5000 
* http://localhost:5000/ucsc?db=hg19&table=knownGene&chr=chr8&start=128739950&end=128762045
* http://localhost:5000/ucsc?db=hg19&table=snp141&chr=chr8&start=128739950&end=12876204