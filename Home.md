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

```sql
# LIMIT outputs only number of rows decided by LIMIT (here it is 10)
# OFFSET skips as many rows as specified (here 5 rows)
$stmt = $pdo->query('SELECT * FROM `my_table` LIMIT 10 OFFSET 5');

# LIMIT can also be used for UPDATE or DELETE etc queries for security then LIMIT 1
# LIMIT and OFFSET are usually used together to build PAGINATION scripts

