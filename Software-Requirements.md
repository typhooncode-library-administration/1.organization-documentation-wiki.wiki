# Software Requirements

## Overview
The Library Management System v1.0.0 is designed to streamline and simplify the management and administrative processes of libraries. By consolidating all library operations into a single, centralized system, the platform aims to reduce bureaucracy and administrative overhead. One key feature is the introduction of a unified library card system, enabling members to access all libraries managed by this software with just one card, regardless of the location. This approach not only simplifies user access but also significantly reduces operational costs by minimizing the need for redundant systems and processes. 

As the system evolves, new features will be iteratively developed and integrated, continually enhancing the efficiency and capabilities of
the platform.

This section outlines the functional and non-functional requirements for the Library Management System. It serves as a guideline for development and ensures that all stakeholders have a common understanding of the system's capabilities.

# Software Requirements for Library Management Systems v1.0.0

### Software Requirements for Library Management Systems v1.0.0

The Library Management System v1.0.0 is designed to efficiently manage and organize all key aspects of library operations. In this initial release, the system will include the following core functionalities:

- **Employee Management:** Keep detailed records of all library employees, their roles, positions, and assigned tasks.
- **Library Member Management:** Manage information about library members, including their types (internal,external and general) and their borrowing rights.
- **Media Access and Management:** Allow users to access media instances, including books and magazines, and manage these inventories effectively.
- **Loan and Reservation System:** Enable users to borrow, reserve, return, and extend loans on available media, with rules and restrictions based on their membership type.
- **Event Management:** Support the organization, registration, and deregistration of events within the library.
- **Centralized Access with a Single Library Card:** Provide all members with a single library card that grants them access to all libraries managed by the system.
- **Loan and Fee Policy Implementation:** Ensure that loans and fees are managed according to the policies set for different user groups(internal,external or general.

This version of the system focuses on reducing administrative overhead, streamlining operations, and improving user experience by centralizing these functions in a unified platform. Future versions will expand on these capabilities, introducing new features and improvements.


### Library

- **Employees:** 
  - A library can have multiple employees (`employees`). Each employee is uniquely identified and has specific roles and positions within the library.
  - An employee is associated with exactly one library at a time.
  - Employees can have multiple roles (`activities`) through the `rel_employee_activities` table.

- **Library Opening Hours:**
  - A library can have different opening hours for different days of the week (`library_opening_hours`).
  - Additionally, a library can have special opening hours (`special_opening_hours`) on holidays or other special occasions that differ from the regular opening hours.

- **Media Inventory:**
  - A library has exactly one media inventory (`media_inventory`), which is an aggregated collection of all media items (books, magazines, etc.) that are managed within the library.
  - The `media_inventory` table is linked to individual media instances (`media_instances`), which contain specific details about each item, including its status and access restrictions.

- **Events:**
  - A library can organize multiple events (`events`) that both members and non-members can register for.
  - Members can register for events through the `rel_event_participants` table. **TODO:** Update ERM to include the capability for non-members to register for events.

- **Library Cards:**
  - A library can issue multiple library cards (`library_cards`) to different members. Each card is associated with a member and provides access to the library's resources.

- **Loan and Fee Policies:**
  - A library has exactly one loan and fee policy (`loan_fee_policies`) that governs the borrowing terms for different types of media (`fk_media_type_id`) and user groups (`member_type`). 
  - This policy includes parameters like maximum loan duration, maximum number of extensions, extension duration, overdue fees, and maximum overdue fees. 
  - The policy differentiates between "internal," "external," and "general" members, ensuring that the borrowing terms are applied appropriately based on the user's membership type.

- **Library Manager:**
  - A library has exactly one manager at a time (`library_managers`). The library manager is also listed as an employee and must be registered in the `employees` table.
  - A library manager can only manage one library at a time. If the `library_id` of the manager is changed, the change will cascade and update the foreign key in the `library_managers` table.
  - Deleting a library is restricted if there are any managers listed in the `library_managers` table. You must first delete the corresponding entries in the `library_managers` table before the library can be deleted.
  - If the `employee_id` of a library manager is changed, the change will cascade and update the foreign key in the `library_managers` table.
  - Deleting an entry in the `employees` table is restricted if the employee is a library manager. If a library manager is fired or leaves the position, a new manager must be assigned in the `library_managers` table by providing a different `employee_id`, or the corresponding entry in the `library_managers` table must be deleted before the employee entry can be removed.

### Employee

- **Association with Libraries:**
  - An employee can only work at one library at a time. This is enforced through the `fk_library_id` in the `employees` table.
  - An employee's job title is managed through the `positions` table, which assigns exactly one job title to the employee at any given time.
  - Employees can have multiple roles or activities, which are managed through the `rel_employee_activities` table that links employees to specific activities (`activities`).

### Member

- **Types of Members:**
  - There are currently three types of members: internal, external, and general.
    - **Internal Users:** These are students or staff who are associated with a university that is registered in the `universities` table. Internal users are registered by employees when they present a valid university enrollment certificate or university ID card.
    - **External Users:** These are students from universities other than the one affiliated with the library. Their access rights depend on whether their university has borrowing privileges at the library, which is managed through the `rel_universities_library_access` table.
    - **General Users:** These are all other users who do not meet the criteria for internal or external users. They are registered as general users.

- **Capabilities:**
  - **Search for Media Items:** Members should be able to search for media items, such as books and magazines, within the library's inventory.
  - **Reserve Media Items:** Members should be able to reserve media items, with permissions based on their role (internal, external, or general).
  - **Borrow Media Items:** Members should be able to borrow media items according to the rules defined in the `loan_fee_policies` table.
  - **Return Media Items:** Members should be able to return borrowed media items individually or all at once.
  - **Event Registration:** Members should be able to register and deregister for library events.

### Summary of Enhancements

The updated structure and functionality as detailed above reflect the system's ability to manage the core operations of a library, including employee management, member management (covering internal, external, and general users), media inventory management, and event organization. The introduction of a centralized loan and fee policy ensures that all borrowing and fee-related activities are consistently applied across different user groups, enhancing the efficiency and user experience within the library system.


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