# Datalayer

## Overview

The datalayer is responsible for managing data storage, retrieval, and database interactions. It includes the database schema, ORM configuration, and data access logic.

## Database Schema

### Tables and Attributes

#### Authors

- `author_id`: INTEGER, Primary Key
- `first_name`: VARCHAR(255)
- `last_name`: VARCHAR(255)
- `birth_date`: DATE

#### Books

- `book_id`: INTEGER, Primary Key
- `title`: VARCHAR(255)
- `publication_date`: DATE
- `isbn`: VARCHAR(13), Unique
- `author_id`: INTEGER, Foreign Key

...

## ORM Configuration

Details about the ORM configuration and how it interacts with the database.

## Data Access Logic

Description of the data access logic, including examples of CRUD operations.
