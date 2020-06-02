# Node + MongoDB

The "full stack" of any web app will consist of a database. Databases are used to save permanent information relating to your web app. So far, the data that we served, accepted, or edited, were saved in Arrays inside of our NodeJS code. This is an impractical solution for storing data that needs to be available for longer, more securely, and more reliably. That's where databases come in. 

Databases come in many shapes and sizes. Some of them are table based, other are based more on JSON-like objects. MongoDB is one such JSON-like database, which is a popular database for web applications. 

MongoDB uses schemas (models for your data) to store data.

One advantage of using a JSON-oriented database is the fact that you don't need to convert the data you would serve with a RESTful API to the extent that you would have to if you used a table-like (SQL-like) database.

### For your first task with MongoDB and Node:

- [Install MongoDB on your computer, and access it using the Mongo CLI](https://docs.mongodb.com/manual/installation/)

- Connect your NodeJS backend to MongoDB using [Mongoose](https://www.npmjs.com/package/mongoose)

- Create a Mongoose Schema for a Song (Title, Artist, Genre, Album ...), Playlist (Created By, Songs, Title ...)

- Perform CRUD Operations, on songs, artists, albums, get familiar with the Mongo Queries.

- Create API endpoints for: 
  - Getting/Adding/Editing/Removing a Playlist
  - Getting/Updating/Editing/Removing a Song
  - Filter Songs by Genre
  - Filter Songs by Artist
  - Filter Songs by Album 


### Resources: 

- [MongoDB vs MySQL](https://www.mongodb.com/compare/mongodb-mysql)

- [Mongoose Schemas](https://mongoosejs.com/docs/guide.html)

- [Mongoose Queries](https://mongoosejs.com/docs/queries.html)