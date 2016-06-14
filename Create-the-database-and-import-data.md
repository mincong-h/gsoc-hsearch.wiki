Create a database in your MySQL database : 

```sql
CREATE SCHEMA `gsoc_hsearch` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci ;
```

Create tables using the SQL dump script home path of the project _gsoc-hsearch_ : 

```shell
$ mysql -u username -p gsoc_hsearch < $GSOC_HSEARCH/src/main/resources/dump-no-data.sql
```

Import data for table `stock` using MySQL Workbench : 

```sql
LOAD DATA LOCAL INFILE '$GSOC_HSEARCH/src/main/resources/yahoo-finance-rht.csv'
  INTO TABLE stock
  FIELDS TERMINATED BY ',' ENCLOSED BY ''
  IGNORE 1 LINES
  (`date`, `open`, `high`, `low`, `close`, `volume`, `adj_close`)
  SET company = 'RHT';
```

Import data for table `address` using MySQL Workbench : 

```sql
LOAD DATA LOCAL INFILE '$GOOGLE_DRIVE/GSoC/open-data-us-addresses/aws-addresses-a-0-5m.csv'
  INTO TABLE address
  FIELDS TERMINATED BY ',' ENCLOSED BY '"';
```