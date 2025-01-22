## 1. MySQL Fundamentals

### Creating a Database

`CREATE DATABASE intern_db;`

**Description:** Creates the intern_db database to store project data.

**Screenshot:** Execution of the command and list of databases (SHOW DATABASES;).







***

### Selecting the Database

`USE intern_db;`

**Description:** Sets intern_db as the active database for operations.
**Screenshot:** Confirmation of the active database.



***

### Creating a Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Description:** Creates a users table with columns for id, name, email, and created_at.

**Screenshot:** Table structure displayed using DESCRIBE users.




***

### Inserting Data
`INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com');`

**Description:** Adds a new user to the users table.

**Screenshot:** The table content after inserting the data (SELECT * FROM users).



***

### Reading Data

`SELECT * FROM users;`

**Description:** Retrieves all records from the `users `table.

**Screenshot:** Table content displaying all rows after the query.



***

### Updating Data

`UPDATE users SET name = 'Jane Doe' WHERE email = 'john@example.com';`

**Description:** Updates the `name `of the user with the `email john@example.com` to `Jane Doe`.
**Screenshot:** Table content before and after the update query.



***

### Deleting Data

`DELETE FROM users WHERE email = 'john@example.com';`

**Description:** Deletes the user with the email `john@example.com` from the users table.

**Screenshot:** Table content before and after the delete query.


***
***



## 2. Laravel Database Configuration

### Updating the `.env` File

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=intern_db
DB_USERNAME=root
DB_PASSWORD=secret
```
**Description:** Configures Laravel to connect to the intern_db MySQL database using the specified credentials.

**Screenshot:** The `.env `file with updated database credentials (sensitive data like passwords should to be blurred).
