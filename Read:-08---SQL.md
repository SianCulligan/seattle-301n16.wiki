**Select query with constraints**
SELECT column, another_column, …
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR …;

```=	Case sensitive exact string comparison (notice the single equals)	col_name = "abc"```

```!= or <>	Case sensitive exact string inequality comparison	col_name != "abcd"```

```LIKE	Case insensitive exact string comparison	col_name LIKE "ABC"```

```NOT LIKE	Case insensitive exact string inequality comparison	col_name NOT LIKE "ABCD"```

```%	Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE)	col_name LIKE "%AT%" (matches "AT", "ATTIC", "CAT" or even "BATS")```

```_	Used anywhere in a string to match a single character (only with LIKE or NOT LIKE)	col_name LIKE "AN_" (matches "AND", but not "AN")```

```IN (…)	String exists in a list	col_name IN ("A", "B", "C")```

```NOT IN (…)	String does not exist in a list	col_name NOT IN ("D", "E", "F")```


**Select query with unique results**
SELECT DISTINCT column, another_column, …
FROM mytable
WHERE condition(s);


**Select query with ordered results**
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;


**Select query with limited rows**
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;


**SELECT query**
SELECT column, another_column, …
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;



**Select query with INNER JOIN on multiple tables**
SELECT column, another_table_column, …
FROM mytable
INNER JOIN another_table 
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;


**Select query with LEFT/RIGHT/FULL JOINs on multiple tables**
SELECT column, another_column, …
FROM mytable
INNER/LEFT/RIGHT/FULL JOIN another_table 
    ON mytable.id = another_table.matching_id
WHERE condition(s)
ORDER BY column, … ASC/DESC
LIMIT num_limit OFFSET num_offset;