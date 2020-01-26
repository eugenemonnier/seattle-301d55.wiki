## Primary Reasons for DB Normalization
1. Minimize duplicate data
    * Duplicate data increases storage and decreases performance
    * Duplicate data becomes more difficult  to maintain data changes
2. Avoid database modification issues
    * Insert Anomaly - Unable to insert new data without the primary key.
![](https://www.essentialsql.com/wp-content/uploads/2014/06/Intro-Insert-Anomaly.png)
    * Update Anomaly - Same information in several rows, requiring multiple updates to be made or inconsistencies will appear.
![](https://www.essentialsql.com/wp-content/uploads/2014/06/Intro-Update-Anomaly.png)
    * Deletion Anomaly - Removing a row causes removal of more than one set of data.
![](https://www.essentialsql.com/wp-content/uploads/2014/06/Intro-Deletion-Anomaly-e1425554658757.png)
3. Simplify queries
    * Without DB normalization, multiple columns may need to be queried to find the same type of data.

## Forms of DB Normalization
* First Normal Form
  * Information is stored in a relational table with each column containing atomic values.
  * There are no repeating groups of columns
* Second Normal Form
  * The table is in first normal form and all the columns depend on the table's primary key.
* Third Normal Form
  * The table is in second normal form and all of its columns are not transitively dependent on the primary key.