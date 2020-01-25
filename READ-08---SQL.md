# SQL

#### Tutorial
http://sqlbolt.com/

## What is SQL?

SQL, or Structured Query Language, is a language designed to allow both technical and non-technical users query, manipulate, and transform data from a relational database. And due to its simplicity, SQL databases provide safe and scalable storage for millions of websites and mobile applications.

## Syntax to Get Data

``` SQL
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

You can add/delete rows, columns, update the information, or remove the table completely