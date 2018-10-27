Welcome to the SQOOP wiki!

mysql -h nn01.itversity.com -u retail_dba -p

### Sqoop import to HDFS:


sqoop list-databases --connect jdbc:mysql://nn01.itversity.com:3306 --username retail_dba --password itversity

sqoop list-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity

sqoop eval --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --query 'select * from categories limit 10'


#### target-dir:

 *Target-dir command will just place the meta data files under the given directory

sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table categories --target-dir /user/shubhaprasadsamal/data/sqoop/categories

hadoop fs -ls /user/shubhaprasadsamal/data/sqoop/categories/


#### warehouse-dir:

 *warehouse-dir command will create a folder with table name under the given directory path and then place the meta data files under the created folder

Incase of import-all-tables, we can't use --target-dir, we have to use --warehouse-dir.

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


#### boundary-query with number of mapper:

- Boundary Query is something that we have to retrive the data w.r.t. a range on the key field

sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table departments --warehouse-dir /user/shubhaprasadsamal/data/sqoop --boundary-query 'select 2,8 from departments' --m 2

hadoop fs -ls /user/shubhaprasadsamal/data/sqoop/departments


#### split-by

* split-by is use full when importing a table which doesn't have primary key. Hence import fails since it expects a filed by which it will splits the data for its boundary condition:


sqoop import --connect "jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity--table departments --target-dir /user/hive/warehouse/retail_ods.db/departments --split-by department_id 


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --query "select * from categories where \$CONDITIONS" --target-dir /user/shubhaprasadsamal/data/sqoop/import-query/categories --split-by category_id


### Sqoop Import to HIVE Databes:


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table departments --hive-import --hive-database SSS_Sqoop

* This will store the data in hive table with default delimeter i.e.

 6 *unrecognized symbol* Outdoors

 7 *unrecognized symbol* Fan Shop


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table categories --hive-import --hive-database SSS_Sqoop --fields-terminated-by '|' --lines-terminated-by '\n'

* This will store the data in hive table with '|' delimeter i.e.

 49|8|MLB

 50|8|NFL

 51|8|NHL 

sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table departments --hive-import --hive-database SSS_Sqoop --fields-terminated-by '|'

6|Outdoors

7|Fan Shop

-- import-all-tables

sqoop import-all-tables --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --hive-import --hive-database SSS_Sqoop --fields-terminated-by '|'


#### Incremental Load/Incremental Import: (Haven't tried)


sqoop import --connect jdbc:mysql://nn01.itversity.com:3306/retail_db --username retail_dba --password itversity --table departments --hive-import --hive-table sss_sqoop.departments --check-columns "department_id" --incremental append --last-value 7 



### Sqoop EXPORT:


*Lets say we want to export the data from Hive/HDFS location to MySQL, then we have to create the table structure first under MySQL and then we have to export*

*Connect to MySQL and create the table structure*

mysql -u retail_dba -h nn01.itversity.com -P 3306 -p (User name is retail_dba & Password is itversity)

or 

mysql -u retail_dba -h nn01.itversity.com -P 3306 -p

show databases;

use retail_export;

create table department_sqoop( department_id int, department_name varchar(30));

describe department_sqoop;


sqoop export --connect jdbc:mysql://nn01.itversity.com:3306/retail_export --username retail_dba --password itversity --table departments --export-dir /apps/hive/warehouse/sss_sqoop.db 