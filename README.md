# Electricity Billing System

## Overview
This is a Java-based desktop application for managing electricity billing operations. The system provides functionality for both administrators and customers to manage electricity bills, customer information, and payment processing.

## Features

### Admin Features
- Add new customers
- View customer details
- Calculate bills for customers
- View deposit details

### Customer Features
- View personal information
- Update personal information
- View bill details
- Pay bills online
- Generate bill receipts

### Utility Features
- Built-in calculator
- Built-in notepad

## Technology Stack
- **Programming Language**: Java
- **GUI Framework**: Java Swing
- **Database**: MySQL
- **JDBC Driver**: MySQL Connector/J 8.1.0

## Project Structure

```
├── .gitignore                      # Git ignore file
├── Electricity Billing System.iml  # IntelliJ IDEA module file
├── MySqlJdbcDriver/               # JDBC driver directory
│   └── mysql-connector-j-8.1.0.jar # MySQL JDBC driver
├── README.md                       # Project documentation
└── src/                            # Source code directory
    ├── META-INF/                   # Manifest information
    │   └── MANIFEST.MF
    ├── electricity/                # Main package
    │   └── billing/
    │       └── system/             # Contains all Java classes
    └── icon/                       # Application icons
        ├── Splash/
        ├── bill.png
        ├── boy.png
        └── ... (other icons)
```

## Key Components

### Database Connection
The application connects to a MySQL database named `Bill_system` using the `database.java` class.

### User Authentication
The system supports two types of users:
- **Admin**: Can manage customers and calculate bills
- **Customer**: Can view and pay their bills

### Bill Calculation
Bills are calculated based on units consumed and additional charges like meter rent, service charge, etc.

## Installation and Setup

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- MySQL Server
- MySQL Connector/J (included in the project)

### Database Setup
1. Create a MySQL database named `Bill_system`
2. Import the database schema (not included in the repository)
3. Update the database connection details in `database.java` if necessary

### Running the Application
1. Compile the Java files
2. Run the `Login.java` class to start the application

## Usage

### Admin Login
- Use admin credentials to access administrative features
- Add new customers and assign meter numbers
- Calculate bills for customers

### Customer Login
- Use customer credentials to access customer features
- View and pay bills
- Update personal information

## Dependencies
- MySQL Connector/J 8.1.0 (included in `MySqlJdbcDriver` directory)
- ResultSet2xml library (external dependency)

## License
This project is licensed under the MIT License - see below for details:


## Contributors
This project was developed as a Java application for electricity billing management.

---
