# FRIDA – Milk Society Management System

FRIDA is a web-based Milk Society Management System designed to help a dairy cooperative manage its day-to-day operations. It brings member information, milk collection records, product and stock details, sales, notifications, complaints, and feedback into one system.

The project aims to reduce manual record-keeping, improve the accuracy of transactions, and make information easier for administrators, managers, and members to access.

## Features

The system is organised around four user areas:

### Admin
- Manage society-related information and user accounts.
- View and approve registered users.
- Manage managers, products, categories, and stock information.
- Set milk rates.
- Publish notifications.
- Review and reply to user complaints and feedback.

### Manager
- Record daily milk collections for members.
- Enter milk collection details, including quantity and fat-related readings.
- Update product stock received by the society.

### User
- Register and maintain a profile.
- View daily milk collection details and related information.
- View bills for a selected period.
- View notifications.
- Submit complaints and feedback and view admin replies.

### Guest
- Access the initial registration and login process.

## Main Modules

- User and account management
- Society, district, and place management
- Milk collection and rate management
- Product, stock, and sales management
- Notifications
- Complaints and feedback
- Billing and collection records

## Technology Stack

The project report identifies the following technologies:

| Layer | Technology |
|---|---|
| Server-side development | PHP |
| Front-end | HTML, CSS, JavaScript |
| Database | MySQL |
| Local web server environment | WAMP / Apache |
| Browser | Mozilla Firefox (listed in the project report) |

## Database

The report describes a relational database with tables for key areas such as:

- `tbl_admin` – administrator details
- `tbl_district` and `tbl_place` – location information
- `tbl_society` – society and manager details
- `tbl_user` – member details
- `tbl_collection` – milk collection records
- `tbl_product` and `tbl_productstock` – products and stock
- `tbl_productsales` – product sales
- `tbl_ratesetting` – milk rate settings
- `tbl_Notification` – notifications
- `tbl_complaint` and `tbl_feedback` – user complaints and feedback

Refer to the project report and the database files in this repository for the complete schema.

## Getting Started

This project was documented for a local PHP and MySQL environment using WAMP.

1. Install and start WAMP (Apache and MySQL).
2. Place the project folder inside the WAMP web root (usually `www`).
3. Create the project database in phpMyAdmin.
4. Import the SQL database file, if included in this repository.
5. Update the database connection settings in the project's PHP configuration file to match your local database credentials.
6. Open the project in your browser through the local server, for example: `http://localhost/<project-folder>/`.

> **Note:** The report describes the technology stack and database tables, but does not specify the exact database name, SQL dump filename, or PHP configuration filename. Check the source files in this repository for those values before running the application.

## Security

The project report describes client-side and server-side validation, access controls for different user roles, and database constraints for primary and foreign keys. These are intended to help prevent invalid input and restrict access to authorised users.

Before deploying this application publicly, review the implementation of password storage, authentication, authorisation, input validation, database access, and error handling. Do not use real member information or production credentials in a public repository.

## Future Improvements

The report identifies the following possible extensions:

- A dedicated mobile application
- More detailed analytics and reporting
- IoT-based automatic milk collection recording
- Online payment integration
- Improved inventory management
- Multi-language support
- Stronger security monitoring
- Machine-learning-based predictions
- Data backup and recovery

These are proposed future enhancements and should not be considered existing features unless they have been implemented in the code.

## Project Documentation

The project report contains the system analysis, requirements, design, database table descriptions, testing and implementation approach, security considerations, maintenance plan, and future enhancement ideas.

## Contributing

Contributions and suggestions are welcome. If you plan to contribute, describe the issue or proposed change clearly and test your changes before submitting a pull request.

## License

No license is specified in the project report. Add a `LICENSE` file before distributing or reusing this project so that the permitted usage is clear.
