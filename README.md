# Student 15 - FSD-II Practical Exam

## Program 1 (E03): Display and Search Student Records Using JDBC

Folder: `Student15_P1`

Develop a JDBC console program that retrieves all records from a Student table and displays them in a readable format. Add an option to search for a student by roll number using PreparedStatement and ResultSet. If no matching record exists, display an appropriate message. Use try-with-resources for JDBC resources and handle SQL exceptions.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.

## Program 2 (H02): Bank Fund Transfer with JDBC Transaction Management

Folder: `Student15_P2`

Design a JDBC banking application with Accounts and Transactions tables. Accept sender account number, receiver account number and transfer amount. Verify that both accounts exist, the amount is positive and the sender has sufficient balance. Debit the sender, credit the receiver and insert a transaction-history record within one transaction using setAutoCommit(false). Commit only if every operation succeeds; otherwise roll back. Display balances and transaction status after completion.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
