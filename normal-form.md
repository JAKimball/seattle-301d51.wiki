# Database Normalization

### Three reasons to normalize a database:

1. Minimize duplicate data
1. Avoid data modification issues
1. Simplify queries

Database tables should, in general, serve a single purpose.  A table serving multiple purposes would require more than one set of facts in order to add records to it correctly. A database should be organized so that updates don't need updating multiple rows.  Deletion of rows should not cause the removal of more than one set of facts.

The three common forms of database normalization:

- First Normal Form (1NF) - Each column contains atomic values, and there are no repeating groups of columns.
- Second Normal Form (2NF) - Tables are in first normal form, and all columns depend on the table primary keys.
- Third Normal Form (3NF) - Tables are in second normal form, and all columns are directly (not transitively) dependant on the primary keys.

There are additional normal forms such as BCNF.

