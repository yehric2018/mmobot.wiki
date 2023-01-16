This page will details how to perform several common operations on the MySQL database on the admin side.

To launch MySQL with root privileges, run the following command on the terminal:
```
sudo mysql
```
To exit the current session, run the following command in the MySQL command line interface:
```
EXIT;
```

## Creating a new database

You will need to go into the root session of the MySQL instance, then you will need to run the following command:
```
CREATE DATABASE IF NOT EXISTS [database-name];
```