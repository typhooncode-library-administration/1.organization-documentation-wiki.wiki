# Software Requirements

## Overview

This section outlines the functional and non-functional requirements for the Library Management System. It serves as a guideline for development and ensures that all stakeholders have a common understanding of the system's capabilities.

## Functional Requirements

### User Management

- **Registration and Login**:
  - Users can register with their email and password.
  - Users can log in with their credentials.
- **Role Assignment**:
  - Admins can assign roles to users (Admin, Librarian, Member).

### Book Management

- **Search Books**:
  - Users can search for books by title, author, or ISBN.
- **Add/Edit/Delete Books**:
  - Admins can add new books to the catalog.
  - Admins can edit book details.
  - Admins can delete books from the catalog.

### Loan Management

- **Borrow Books**:
  - Members can borrow books if they are available.
  - The system updates the book status and loan history.
- **Return Books**:
  - Members can return borrowed books.
  - The system updates the book status and loan history.
- **Reminder Notifications**:
  - The system sends reminders to users for upcoming return dates.

## Non-functional Requirements

### Performance

- The system must handle 1000 concurrent user requests without performance degradation.
- Page load times should not exceed 2 seconds.

### Security

- All data transmissions must be encrypted using SSL/TLS.
- Users must use strong passwords that meet complexity requirements.

### Scalability

- The system must support horizontal scaling to accommodate an increasing user base.
- The system should be able to scale to 10,000 users with minimal configuration changes.

### Reliability

- The system must have an uptime of 99.9%.
- Data backups must be performed daily and stored securely.

## User Roles and Permissions

### Admin

- Can manage users and roles.
- Can add, edit, and delete books.
- Can view all loan records.

### Librarian

- Can manage books.
- Can view and manage loan records.

### Member

- Can search for and borrow books.
- Can view their loan history.
- Can update their profile information.

## Business Processes and Workflows

### Registration Process

1. User enters registration details (name, email, password).
2. System sends a confirmation email.
3. User clicks on the confirmation link to activate the account.

### Book Borrowing

1. User searches for a book.
2. User selects a book and clicks "Borrow".
3. System checks availability and updates the book status.
4. System adds the loan record to the user's history.
5. System sends a confirmation email to the user.

## Entity-Relationship Model (ERM)

### ERM Diagram

![ERM Diagram](path_to_erm_diagram_image)

### Entity Descriptions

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

### Relationships

Description of the relationships between entities.
