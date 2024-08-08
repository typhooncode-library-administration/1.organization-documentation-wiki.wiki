# Data Layer: Data Access Logic and ERM

## Overview

The datalayer is responsible for managing data storage, retrieval, and database interactions. It includes the database schema, ORM configuration, and data access logic.

## Entity-Relationship Model (ERM)

### ERM Diagram


![Database Structure](https://github.com/typhooncode-library-administration/1.organization-documentation-wiki/blob/main/ERM_Library_Management_System.png)

### Entity Descriptions

#### Activities
- **activity_id**: `SERIAL PRIMARY KEY`
- **activity_name**: `VARCHAR(100) NOT NULL`
- **activity_description**: `TEXT`

#### Authors
- **author_id**: `SERIAL PRIMARY KEY`
- **title**: `VARCHAR(100)`
- **first_name**: `VARCHAR(100)`
- **last_name**: `VARCHAR(100)`
- **birth_date**: `DATE`

#### Books
- **book_id**: `SERIAL PRIMARY KEY`
- **fk_media_id**: `INT NOT NULL REFERENCES media(media_id)`
- **title**: `VARCHAR(100) NOT NULL`
- **isbn_10**: `VARCHAR(15)`
- **dewey_decimal**: `TEXT`
- **binding**: `VARCHAR(100)`
- **language**: `VARCHAR(30)`
- **edition**: `VARCHAR(30)`
- **page_count**: `INT`
- **dimensions**: `VARCHAR(100)`
- **structured_dimensions**: `VARCHAR(100)`
- **overview**: `TEXT`
- **excerpt**: `TEXT`
- **synopsis**: `TEXT`
- **reviews**: `TEXT`
- **related_books**: `TEXT`
- **other_isbns**: `VARCHAR(20)`

#### Employees
- **employee_id**: `SERIAL PRIMARY KEY`
- **fk_library_id**: `INT NOT NULL REFERENCES libraries(library_id)`
- **fk_position_id**: `INT NOT NULL REFERENCES positions(position_id)`
- **fk_supervisor_id**: `INT NOT NULL REFERENCES employees(employee_id)`
- **first_name**: `VARCHAR(50) NOT NULL`
- **last_name**: `VARCHAR(50) NOT NULL`
- **birth_date**: `DATE NOT NULL`
- **email**: `VARCHAR(100) UNIQUE NOT NULL`
- **landline_area_code**: `VARCHAR(10)`
- **landline_number**: `VARCHAR(20)`
- **hire_date**: `DATE NOT NULL`
- **position**: `VARCHAR(100)`
- **is_supervisor**: `BOOLEAN DEFAULT FALSE NOT NULL`

#### Events
- **event_id**: `SERIAL PRIMARY KEY`
- **fk_library_id**: `INT NOT NULL REFERENCES libraries(library_id)`
- **floor**: `SMALLINT`
- **room**: `VARCHAR(10)`
- **title**: `VARCHAR(100) NOT NULL`
- **description**: `TEXT`
- **start_time**: `TIMESTAMP NOT NULL`
- **end_time**: `TIMESTAMP NOT NULL`
- **max_participants**: `SMALLINT NOT NULL`
- **registered_participants**: `SMALLINT`

#### Genres
- **genre_id**: `SERIAL PRIMARY KEY`
- **genre**: `VARCHAR(50) NOT NULL`

#### Libraries
- **library_id**: `SERIAL PRIMARY KEY`
- **library_name**: `VARCHAR(100) NOT NULL`
- **street**: `VARCHAR(100) NOT NULL`
- **house_number**: `VARCHAR(10) NOT NULL`
- **city**: `VARCHAR(50) NOT NULL`
- **postal_code**: `VARCHAR(10) NOT NULL`
- **latitude**: `DECIMAL(9,6) NOT NULL`
- **longitude**: `DECIMAL(9,6) NOT NULL`
- **country_code**: `VARCHAR(5) NOT NULL`
- **landline_area_code**: `VARCHAR(5)`
- **landline_number**: `VARCHAR(20)`
- **email**: `VARCHAR(100) NOT NULL`
- **established_date**: `DATE`
- **total_study_seats**: `SMALLINT`
- **total_parking_spots**: `SMALLINT`
- **total_books**: `INT`

#### Library Cards
- **library_card_id**: `SERIAL PRIMARY KEY`
- **fk_member_id**: `INT NOT NULL REFERENCES members(member_id)`
- **fk_library_id**: `INT NOT NULL REFERENCES libraries(library_id)`
- **status**: `ENUM('active', 'invalid', 'expired')`
- **card_number**: `VARCHAR(20) UNIQUE`
- **issue_date**: `DATE NOT NULL`
- **extension_date**: `DATE`
- **expiry_date**: `DATE NOT NULL`

#### Library Opening Hours
- **fk_library_id**: `INT PRIMARY KEY NOT NULL REFERENCES libraries(library_id)`
- **day_of_week**: `SMALLINT PRIMARY KEY`
- **open_time**: `TIME NOT NULL`
- **close_time**: `TIME NOT NULL`

#### Loans
- **loan_id**: `SERIAL PRIMARY KEY`
- **fk_member_id**: `INT NOT NULL REFERENCES members(member_id)`
- **loan_date**: `DATE NOT NULL DEFAULT CURRENT_TIMESTAMP`
- **due_date**: `DATE NOT NULL`
- **return_date**: `DATE NOT NULL`
- **status**: `ENUM('on_loan', 'returned', 'lost') DEFAULT 'on_loan'`

#### Loan Extensions
- **extension_id**: `SERIAL PRIMARY KEY`
- **fk_loan_id**: `INT NOT NULL REFERENCES loans(loan_id)`
- **extensions_used**: `INT NOT NULL DEFAULT 0`
- **extension_date**: `DATE NOT NULL`
- **new_due_date**: `DATE NOT NULL`

#### Loan Fee Policies
- **policy_id**: `SERIAL PRIMARY KEY`
- **fk_media_type_id**: `INT NOT NULL REFERENCES media_types(media_type_id)`
- **fk_library_id**: `INT NOT NULL REFERENCES libraries(library_id)`
- **member_type**: `ENUM('general', 'internal') NOT NULL`
- **max_loan_duration**: `INT NOT NULL`
- **max_extensions**: `INT NOT NULL`
- **extension_duration**: `INT NOT NULL`
- **overdue_fee**: `DECIMAL(10,2) NOT NULL`
- **max_overdue_fee**: `DECIMAL(10,2) NOT NULL`

#### Magazines
- **magazine_id**: `SERIAL PRIMARY KEY`
- **fk_media_id**: `INT NOT NULL REFERENCES media(media_id)`
- **publisher**: `VARCHAR(255) NOT NULL`

#### Media
- **media_id**: `SERIAL PRIMARY KEY`
- **fk_media_type_id**: `INT NOT NULL REFERENCES media_types(media_type_id)`
- **title**: `VARCHAR(100) NOT NULL`
- **publish_date**: `DATE NOT NULL`
- **language**: `VARCHAR(30) NOT NULL`

#### Media Instances
- **instance_id**: `SERIAL PRIMARY KEY`
- **fk_media_inventory_id**: `INT NOT NULL REFERENCES media_inventory(media_inventory_id)`
- **status**: `ENUM('available', 'checked_out', 'reserved', 'lost')`
- **location**: `VARCHAR(100)`
- **access_restriction**: `ENUM('general', 'internal', 'reference_only')`

#### Media Inventory
- **media_inventory_id**: `SERIAL PRIMARY KEY`
- **fk_library_id**: `INT NOT NULL REFERENCES libraries(library_id)`
- **fk_media_id**: `INT NOT NULL REFERENCES media(media_id)`
- **total_quantity**: `INT NOT NULL`
- **available_quantity**: `INT DEFAULT 0`
- **checked_out_quantity**: `INT DEFAULT 0`
- **lost_quantity**: `INT DEFAULT 0`

#### Media Types
- **media_type_id**: `SERIAL PRIMARY KEY`
- **media_type_name**: `VARCHAR(50) NOT NULL`

#### Positions
- **position_id**: `SERIAL PRIMARY KEY`
- **position_name**: `VARCHAR(100)`
- **position_description**: `TEXT`

#### Publishers
- **publisher_id**: `SERIAL PRIMARY KEY`
- **publisher_name**: `VARCHAR(255) NOT NULL`

#### Special Opening Hours
- **fk_library_id**: `INT PRIMARY KEY NOT NULL REFERENCES libraries(library_id)`
- **special_date**: `DATE PRIMARY KEY NOT NULL`
- **open_time**: `TIME NOT NULL`
- **close_time**: `TIME NOT NULL`
- **description**: `VARCHAR(255)`

#### Universities
- **university_id**: `SERIAL PRIMARY KEY`
- **university_name**: `VARCHAR(255) NOT NULL`
- **postal_code**: `VARCHAR(5) NOT NULL`

### Relationship Tables

#### rel_authors_books
- **fk_author_id**: `INT PRIMARY KEY NOT NULL REFERENCES authors(author_id)`
- **fk_book_id**: `INT PRIMARY KEY NOT NULL REFERENCES books(book_id)`

#### rel_employees_activities
- **fk_employee_id**: `INT PRIMARY KEY NOT NULL REFERENCES employees(employee_id)`
- **fk_activity_id**: `INT PRIMARY KEY NOT NULL REFERENCES activities(activity_id)`

#### rel_event_participants
- **fk_event_id**: `INT PRIMARY KEY NOT NULL REFERENCES events(event_id)`
- **fk_member_id**: `INT PRIMARY KEY NOT NULL REFERENCES members(member_id)`

#### rel_genre_books
- **fk_genre_id**: `INT PRIMARY KEY NOT NULL REFERENCES genres(genre_id)`
- **fk_book_id**: `INT PRIMARY KEY NOT NULL REFERENCES books(book_id)`

#### rel_loan_items
- **loan_item_id**: `SERIAL PRIMARY KEY`
- **fk_loan_id**: `INT NOT NULL REFERENCES loans(loan_id)`
- **fk_media_instance_id**: `INT NOT NULL REFERENCES media_instances(instance_id)`
- **status**: `ENUM('on_loan', 'returned', 'lost') DEFAULT 'on_loan'`

#### rel_media_inventory_media
- **fk_media_id**: `INT PRIMARY KEY NOT NULL REFERENCES media(media_id)`
- **fk_media_inventory_id**: `INT PRIMARY KEY NOT NULL REFERENCES media_inventory(media_inventory_id)`

#### rel_publishers_books
- **fk_publisher_id**: `INT PRIMARY KEY NOT NULL REFERENCES publishers(publisher_id)`
- **fk_book_id**: `INT PRIMARY KEY NOT NULL REFERENCES books(book_id)`


### Relationships

Description of the relationships between entities.

## Database Schema

### Tables and Attributes

Details of tables and attributes as per the ERM.

## ORM Configuration

Details about the ORM configuration and how it interacts with the database.

## Data Access Logic

Description of the data access logic, including examples of CRUD operations.
