Welcome to the SQOOP wiki!

### Sqoop:


sqoop list-databases --connect jdbc:mysql://nn01.itversity.com:3306 --username retail_dba --password itversity

sqoop list-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity

sqoop eval --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --query 'select * from categories limit 10'


#### target-dir:


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table categories --target-dir /user/shubhaprasadsamal/data/sqoop/categories

hadoop fs -ls /user/shubhaprasadsamal/data/sqoop/categories/


#### warehouse-dir:


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table orders --warehouse-dir /user/shubhaprasadsamal/data/sqoop/

hadoop fs -ls /user/shubhaprasadsamal/data/sqoop/

hadoop fs -ls /user/shubhaprasadsamal/data/sqoop/orders


#### delete-target-dir: Not Working

sqoop import-all-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --warehouse-dir /user/shubhaprasadsamal/data/sqoop --delete-target-dir


#### all-tables & sequence file:


sqoop import-all-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --warehouse-dir /user/shubhaprasadsamal/data/sqoop/sequence/ --as-sequencefile


#### Different file Types:

* Text file is by default

sqoop import-all-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --warehouse-dir /user/shubhaprasadsamal/data/sqoop/sequence/ --as-textfile


sqoop import-all-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --warehouse-dir /user/shubhaprasadsamal/data/sqoop/avro/ --as-avrodatafile

hadoop fs -tail /user/shubhaprasadsamal/data/sqoop/avro/categories/part-m-00000.avro


