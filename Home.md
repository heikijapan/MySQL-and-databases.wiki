Welcome to the MySQL-and-databases wiki!

## MISC
1. use **snakecase (underscores)** for DB and table names in `SQL` eg `all_about_coding` is a good DB/table name

## Basic commands in SQL

```sql
-- counts number of rows in the table and creates an aliase 'total'
'SELECT COUNT(*) AS `total` FROM `entries`';
```

```sql
# gives all permissions to a user@localhost
'GRANT ALL PRIVILEGES ON *.* TO `heiki`@`localhost`';
```