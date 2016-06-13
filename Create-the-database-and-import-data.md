Create a database in your MySQL database : 

```sql
CREATE SCHEMA `gsoc_hsearch` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci ;
```

Go the the home path of the project _gsoc-hsearch_ : 

*  Create tables

   ```shell
   $ mysql -u username -p gsoc_hsearch < ./src/main/resources/dump-no-data.sql
   ```

