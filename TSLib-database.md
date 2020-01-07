# TypeScript Library - Application data

### Purpose

Now that we know how to encrypt data it is time to connect to the database. We have already seen how to use Firebase, but now we will write some code to really store and encrypt data into the database.

## Task 1: Interfaces

First, we will define interface for database access. The interface is quite straightforward. We have a function save, that saves item to database and we have another function load, that extracts data from the database.