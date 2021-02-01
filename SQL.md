# SQL
The RedstoneAPI provides an interface for sql drivers.
By default there are MySQL and SQLite.

## Create an instance
```java
// Use a MySQL connection
SQL sql = new MySQL("localhost", 3306, "database", "username", "password");

// Or use a SQLite3 file.
SQL sql = new SQLite("database.db");

// Or use a SQLite3 database in memory (for example for testing)
SQL sql = new SQLite(SQLite.MEMORY);
```

## SQL-interface
The SQL-interface provides 4 methods to control the sql database.

### update
The update method is only recommended to by used for creating and deleting tables. It is **NOT** recommended to use it to insert, delete or update values.
```java
// Create a new table
sql.update("CREATE TABLE IF NOT EXISTS table (uuid text, username text)");
```

### query
The query method is **NOT** recommended to query for a specific rows. It is recommended for query an entire table.
```java
ResultSet rs = sql.query("SELECT * FROM table");
```

### prepareStatement
This method is used for both updates and querys.

#### update
To insert rows you can use following example. This works the same for updates and other update requests.
```java
// Use a '?' as placeholder for your values
PreparedStatement ps = sql.prepareStatement("INSERT INTO table VALUES (?, ?)");

// Set the values for the update with index starting at 1
ps.setString(1, "uuid");
ps.setString(2, "username");

// Execute the update
ps.executeUpdate();
```

#### query
To query rows you can use following example.
```java
// Use a '?' as placeholder for your values
PreparedStatement ps = sql.prepareStatement("SELECT * FROM table WHERE uuid = ?");

// Set the values for the update with index starting at 1
ps.setString(1, "uuid");

// Execute the query
ResultSet rs = ps.executeQuery();
```

### close
This method is used to safely close the database connection.
```java
sql.close();
```
