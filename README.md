# 🚗 Driving & Vehicle License Department (DVLD)

A desktop application developed using **C# and .NET Framework 4.8** to manage driving license services, applications, drivers, and license operations.

The system provides an organized way to manage the driving license issuance process and related administrative operations.

## 🚀 Technologies Used

- C#
- .NET Framework 4.8
- Windows Forms (WinForms)
- ADO.NET
- SQL Server
- Object-Oriented Programming (OOP)
- Layered Architecture

## ✨ Features

### 👤 User Management

- User authentication and login.
- User information management.
- Role-based access and permissions.

### 🧑 Person Management

- Add, update, delete, and search for people.
- Manage personal information.
- View person details.

### 📝 Application Management

- Create and manage applications.
- Handle Local Driving License applications.
- Track application status.

### 🚘 License Management

- Issue driving licenses.
- Manage local driving licenses.
- View driver and license information.
- Manage license operations.

### 🔒 Security & Logging

- Password hashing.
- Application event logging.
- User activity tracking.

## 🏗️ Project Architecture

The project follows a **Layered Architecture** to separate business logic, data access, and the user interface.

- **DVLD:** Windows Forms user interface.
- **DVLD_Business:** Business logic and application rules.
- **DVLD_DataAccess:** Database operations using ADO.NET.

This separation improves maintainability, organization, and code reusability.

## 🗄️ Database

The application uses **SQL Server** to manage system data, including:

- People and users.
- Applications.
- Drivers and licenses.
- License-related operations.

## ⚙️ Getting Started

### Prerequisites

- Visual Studio.
- .NET Framework 4.8 Developer Pack.
- SQL Server.
- SQL Server Management Studio (SSMS).

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AhmedAmer222/DVLD.git
   ```

2. Open the solution in Visual Studio.

3. Create and configure the SQL Server database.

4. Update the database connection string in the project configuration.

5. Build and run the application.

## 👨‍💻 Author

**Ahmed Amer**

C# / .NET Developer

GitHub: [AhmedAmer222](https://github.com/AhmedAmer222)
