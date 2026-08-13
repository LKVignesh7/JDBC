# DEMO.java — Line-by-Line Explanation

## The Program

```java
import java.sql.*;
public class DEMO {
    public static void main(String[] args) throws Exception {
        String sql = "select name from employees where id=2";
        String url = "jdbc:postgresql://localhost:5432/mydb";
        String username = "postgres";
        String password = "1505";
        Connection con = DriverManager.getConnection(url, username, password);
        Statement st = con.createStatement();
        ResultSet rs = st.executeQuery(sql);
        if (rs.next()) {
            String name = rs.getString(1);
            System.out.println(name);
        } else {
            System.out.println("No employee found with id=2");
        }
        rs.close();
        st.close();
        con.close();
    }
}
```

## Overview

This program connects to a PostgreSQL database, runs a fixed SQL query to
find the employee with `id = 2`, and prints that employee's name — or a
"not found" message if no such row exists.

## Line-by-Line Breakdown

### `import java.sql.*;`
Imports all classes from the `java.sql` package — `Connection`,
`Statement`, `ResultSet`, `DriverManager`, `SQLException`, etc. This is
JDBC's core API.

### `public static void main(String[] args) throws Exception {`
Instead of a `try/catch` block, this method declares `throws Exception` —
meaning if anything goes wrong (bad connection, SQL error, etc.), the
exception isn't handled here. It propagates up and out of `main`, which
crashes the program with a printed stack trace. This is shorter to write
than a try/catch, but less graceful — the program terminates immediately
rather than handling the error.

### `String sql = "select name from employees where id=2";`
The SQL query as a plain string, with the `id` value **hardcoded** directly
into the text. This is a `Statement`-style query — no parameters, no
placeholders.

### `String url = "jdbc:postgresql://localhost:5432/mydb";`
The **JDBC URL** — tells JDBC three things:
- `jdbc:postgresql:` → use the PostgreSQL driver
- `localhost:5432` → database server address and port (5432 is PostgreSQL's
  default port)
- `mydb` → the specific database to connect to

### `String username = "postgres"; String password = "1505";`
Credentials for authenticating with the database.

### `Connection con = DriverManager.getConnection(url, username, password);`
Opens the actual connection to PostgreSQL. Note there's no `Class.forName(...)`
call here — that's fine, since modern JDBC (4.0+) auto-discovers the driver
from the classpath as long as the PostgreSQL driver JAR is present.
`DriverManager` returns a `Connection` object representing the live session.

### `Statement st = con.createStatement();`
Creates a plain `Statement` object — used for running static SQL with no
parameters. Unlike `PreparedStatement`, the SQL text is sent to the
database exactly as written, recompiled every time it runs.

### `ResultSet rs = st.executeQuery(sql);`
Executes the query and returns a `ResultSet` — a cursor over the rows that
match. Since `id` is a primary key, at most one row can match here.

### `if (rs.next()) { ... } else { ... }`
- `rs.next()` moves the cursor to the first row and returns `true` if a row
  exists, `false` if the query found nothing.
- **This `if/else` matters**: without it, calling `rs.getString(1)` on an
  empty `ResultSet` would throw a `SQLException` ("ResultSet not
  positioned on a valid row"). Checking `rs.next()` first avoids that crash
  and lets the program print a friendly message instead.

### `String name = rs.getString(1);`
Reads the value of the **first column** in the current row (1-indexed, not
0-indexed). Since the query only selected `name`, column `1` is `name`.
This works, but is fragile — see the note below.

### `System.out.println(name);`
Prints the retrieved name to the console.

### `System.out.println("No employee found with id=2");`
Runs instead, if `rs.next()` returned `false` — i.e., no employee with
`id = 2` exists in the table.

### `rs.close(); st.close(); con.close();`
Releases resources back to the database and JVM — the `ResultSet`, then
the `Statement`, then the `Connection`. Closing them in reverse order of
creation is a decent habit, though not strictly required.

## What Happens When You Run It

1. Connects to `mydb` on your local PostgreSQL server.
2. Asks: "give me the `name` of the employee where `id = 2`."
3. If a matching row exists, prints the name; otherwise prints a "not
   found" message.
4. Closes everything cleanly.
5. If anything fails at any step (bad password, table missing, etc.), the
   program crashes with an unhandled stack trace, since there's no
   try/catch.

## Worth Knowing (Not Bugs, But Good Follow-Ups)

- **No try/catch**: `throws Exception` is quick for small demos/scripts,
  but in real applications you generally want a `try/catch` (or
  try-with-resources) so errors are handled gracefully instead of crashing
  the whole program.
- **Hardcoded `id=2`**: fine for a one-off test, but the moment that value
  comes from user input, this pattern is vulnerable to **SQL injection**.
  Switching to `PreparedStatement` with a `?` placeholder and
  `ps.setInt(1, 2)` fixes this and is the safer default habit.
- **`rs.getString(1)` by index**: works here since there's only one
  selected column, but `rs.getString("name")` is more readable and less
  fragile if the `SELECT` list ever changes order or gains columns.
- **Resource leak on exception**: if `executeQuery()` throws, the program
  exits via the uncaught exception and never reaches
  `rs.close()/st.close()/con.close()` — the connection stays open until the
  JVM process ends. Try-with-resources avoids this automatically.
