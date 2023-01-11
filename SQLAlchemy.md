This page will detail some nuances with SQLAlchemy as it is used throughout the project.

## Notes from Official Documentation
- Engine: Global object created once for a database server, acting as central source of connections to a single database
- Connection: How you interact with the database
  - Try to limit scope of using this object to a specific context using the Python "with" statement
  - Need to manually call "Connection.commit()" before the connection scope is released
  - You can also use "Engine.begin()" to acquire a connection, which will COMMIT at the end if successful at the end of the block (or ROLLBACK on exception)
  - DDL (Data Definition Language): SQL statements that create, modify, or remove schema-level constructs (i.e. CREATE TABLE)
- ORM Session: fundamental transactional/database interactive object with ORM
  - Utilizes a Connection internally to emit SQL
  - You can execute SQL statements using the session with session.execute