# Database Normalization
[link to article](https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/)

Tables should be limited to one purpose to 
- reduce duplicate data in the database,
- minimize or avoid data modification issues, and 
- simplify queries. 

## 3 Common Forms of Database Normalization
- 1st normal form (1NF)
>The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
- 2nd normal form (2NF)
>The table is in first normal form and all the columns depend on the table’s primary key.
- 3rd normal form (3NF)
>The table is in second normal form and all of its columns are not transitively dependent on the primary key.

