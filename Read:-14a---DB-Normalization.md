_Database normalization is the process of structuring a relational database in accordance with a series of so-called normal forms in order to reduce data redundancy and improve data integrity._

**Intro**
* Database normalization is a process used to organize a database into tables and columns.
* By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications
* As tables satisfy each successive database normalization form, they become less prone to database modification anomalies and more focused toward a sole purpose or topic.

**Reasons **
* 1. minimize duplicate data, 2. minimize or avoid data modification issues, and 3. simplify queries

**Data Duplication and Modification Anomalies**
* Insert Anomaly
* Update Anomaly
* Deletion Anomaly

**Search and Sort Issues**
* By separating tables, you can eliminate or reduce anomalies & simplify your SQL statements. By separating the data into different tables. This puts the data into tables serving a single purpose.

**Definition of Database Normalization**
* There are three common forms of database normalization: 1st, 2nd, and 3rd normal form. They are also abbreviated as 1NF, 2NF, and 3NF respectively.
* Forms are progressive, to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form, and 2nd normal form must adhere to those for 1st normal form.
* First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
* Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
* Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key