In this section we describe the persistence layer. This is used to store all the data used by the system, for example the orders details. We decided to use a database because we can store and load snapshots of the system, solutions found and made some statistics over that data.

## Technologies

Here the list of the technologies used for this layer:
* **MongoDB:** one of the most popular NoSQL database.
* **Hibernate OGM:** a stable and famous ORM.

We choose a NoSql database because is more flexible than a relational one and we need this feature due to the fact that this project can easily change over time. Moreover, we add an ORM because we want to add a level of abstraction between the database and the application that can hide the interaction through POJOs.