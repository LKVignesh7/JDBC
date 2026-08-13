# JDBCExample.java — Line-by-Line Explanation

## The Program

```java
import java.sql.*;
public class JDBCExample {
    public static void main(String[] args) {
        String url = "jdbc:postgresql://localhost:5432/mydb";
        String user = "postgres";
        String password = "your_postgres_password";
        try {
            // PostgreSQL driver instead of MySQL's
            Class.forName("org.postgresql.Driver");
            Connection con = DriverManager.getConnection(url, user, password);
            PreparedStatement ps = con.prepareStatement(
                "SELECT * FROM employees WHERE dept = ?");
            ps.setString(1, "Engineering");
            ResultSet rs = ps.executeQuery();
            while (rs.next()) {
                System.out.println(rs.getString("name") + " - " + rs.getDouble("salary"));
            }
            rs.close();
            ps.close();
            con.close();
        } catch (SQLException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

## Overview

This program connects to a PostgreSQL database, runs a parameterized query
to find all employees in the "Engineering" department, and prints their
names and salaries.

## Line-by-Line Breakdown

### `import java.sql.*;`
Imports all classes from the `java.sql` package — `Connection`, `Statement`,
`PreparedStatement`, `ResultSet`, `DriverManager`, `SQLException`, etc. This
is JDBC's core API.

### `String url = "jdbc:postgresql://localhost:5432/mydb";`
The **JDBC URL** — tells JDBC three things:
- `jdbc:postgresql:` → use the PostgreSQL driver
- `localhost:5432` → database server address and port (5432 is PostgreSQL's
  default port)
- `mydb` → the specific database to connect to

### `String user = "postgres"; String password = "your_postgres_password";`
Credentials for authenticating with the database.

### `Class.forName("org.postgresql.Driver");`
Loads the PostgreSQL JDBC driver class into memory, which registers it with
`DriverManager`. **Technically optional** in modern JDBC (4.0+, Java 6+) —
drivers on the classpath are auto-discovered via a `META-INF/services` file.
It's kept here mostly out of habit/older convention, or to fail fast with a
clear error if the driver JAR is missing.

### `Connection con = DriverManager.getConnection(url, user, password);`
This is where the actual network connection to PostgreSQL happens.
`DriverManager` picks the right driver (based on the `jdbc:postgresql:`
prefix) and returns a `Connection` object representing your live session
with the database.

### `PreparedStatement ps = con.prepareStatement("SELECT * FROM employees WHERE dept = ?");`
Creates a **precompiled SQL statement** with a placeholder (`?`) instead of
a hardcoded value. The database parses and plans this query ahead of time —
this is both faster for repeated execution and safe from SQL injection,
since the parameter is never concatenated into the SQL string.

### `ps.setString(1, "Engineering");`
Fills in the first `?` placeholder with the string `"Engineering"`. The `1`
refers to the parameter's position (1-indexed, not 0-indexed like arrays).

### `ResultSet rs = ps.executeQuery();`
Runs the query against the database and returns a `ResultSet` — essentially
a cursor pointing to a table of matching rows, which you step through one
at a time.

### `while (rs.next()) { ... }`
- `rs.next()` moves the cursor to the next row and returns `true` if a row
  exists, `false` when there are no more rows (this also advances past
  row -1 the first time it's called — `ResultSet` starts positioned
  *before* the first row).
- `rs.getString("name")` and `rs.getDouble("salary")` pull the values from
  those named columns **in the current row**.
- This loop runs once per matching employee, printing each one.

### `rs.close(); ps.close(); con.close();`
Releases resources back to the database and JVM — the `ResultSet`, then the
`PreparedStatement`, then the `Connection`. Closing them in reverse order of
creation is a decent habit, though not strictly required. Failing to close
these (especially `Connection`) can leak database connections, which —
given databases have a connection limit — will eventually cause new
connections to fail.

### `catch (SQLException | ClassNotFoundException e) { e.printStackTrace(); }`
A **multi-catch block** handling two possible exception types:
- `SQLException` — thrown by almost any JDBC operation (bad URL, wrong
  password, table doesn't exist, network drop, etc.)
- `ClassNotFoundException` — thrown by `Class.forName(...)` if the
  PostgreSQL driver JAR isn't on the classpath

`e.printStackTrace()` prints the full error trace to help you debug what
went wrong.

## What Happens When You Run It

1. Connects to `mydb` on your local PostgreSQL server.
2. Asks: "give me all rows from `employees` where `dept = 'Engineering'`."
3. Loops through the results, printing each employee's name and salary.
4. Closes everything cleanly.
5. If anything fails at any step, the whole thing is caught and the error
   is printed instead of crashing silently.

## Worth Knowing (Not Bugs, But Good Follow-Ups)

- **Resource leak on exception**: if `executeQuery()` or a later line
  throws, the code jumps straight to `catch` and skips the `close()` calls
  — `con`, `ps`, and `rs` stay open. Wrapping the closes in a `finally`
  block, or using try-with-resources, fixes this.
- **`SELECT *`**: fine for quick scripts, but naming columns explicitly
  (`SELECT name, salary FROM ...`) is more robust — it won't silently break
  if the table's columns change order or a new column is added.
