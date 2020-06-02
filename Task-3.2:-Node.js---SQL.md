
The "full-stack" of any web app will consist of a database. Databases are used to save permanent information relating to your web app. So far, the data that we served, accepted, or edited, were saved in Arrays inside of our NodeJS code. This is an impractical solution for storing data that needs to be available for longer, more securely, and more reliably. That's where databases come in. 

Databases come in many shapes and sizes. Some of them are table-based, others are based more on JSON-like objects. MySQL is one of the most widely used Database Management System around the world.  

SQL uses _tables_ to store information. Each table has multiple rows. Each row is identified by a unique key, known as the primary key.

### Installation 
- [Install on Windows](https://www.liquidweb.com/kb/install-mysql-windows/)
- [Install on Linux](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04)
- [Install on MacOS](https://medium.com/employbl/how-to-install-mysql-on-mac-osx-5b266cfab3b6)

### For your first task with SQL and Node:

- Connect your NodeJS backend to MySQL Server using an [ORM](https://blog.bitsrc.io/what-is-an-orm-and-why-you-should-use-it-b2b6f75f5e2a)  such as [Sequelize](https://sequelize.readthedocs.io/en/latest/docs/getting-started/)

- Create a Schema for your music library and the following tables:
 - Song (Title, Artist, Genre, Album ...)
 - Playlist (Created By, Songs, Title ...)

- Perform CRUD Operations, on songs, artists, albums, get familiar with the SQL Queries.

- Create API endpoints for: 
  - Getting/Adding/Editing/Removing a Playlist
  - Getting/Updating/Editing/Removing a Song
  - Filter Songs by Genre
  - Filter Songs by Artist
  - Filter Songs by Album 

### Resources: 

 - [Introduction to SQL](https://www.w3schools.com/sql/sql_intro.asp)
 - [Deep dive into Sequelize](https://medium.com/@paigen11/sequelize-the-orm-for-sql-databases-with-nodejs-daa7c6d5aca3) 
 - [Keys in SQL](https://www.dotnettricks.com/learn/sqlserver/different-types-of-sql-keys)
 - [Join Operations in SQL](https://www.tutorialspoint.com/sql/sql-using-joins.htm)