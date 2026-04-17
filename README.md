# 📘 Lab04 - Campus Staff Payment System

## 📌 Project Overview
This project is a Java-based application developed using Maven. It simulates a Campus Staff Payment System that manages different types of university staff and calculates their monthly payments.

The system demonstrates core Object-Oriented Programming (OOP) concepts such as:
- Inheritance
- Abstraction
- Encapsulation
- Polymorphism
- Static members
- Final classes and methods

## 🏗️ Project Structure
Lab04/
 └── mavenproject1/
     ├── pom.xml
     └── src/main/java/com/mycompany/mavenproject1/
         ├── Lab04Main.java
         ├── StaffMember.java
         ├── Lecturer.java
         ├── LabAssistant.java
         ├── UniversityPolicy.java
         └── Mavenproject1.java

## ⚙️ Technologies Used
- Java (JDK 25)
- Maven

## 👨‍💻 Classes Description

### 🔹 StaffMember (Abstract Class)
- Base class for all staff members
- Contains common attributes:
  - Full Name
  - Staff ID
  - Department
- Features:
  - Abstract method: calculateMonthlyPayment()
  - Static staff counter
  - Final method for displaying basic details

### 🔹 Lecturer (Subclass)
- Extends StaffMember
- Attributes:
  - Course count
  - Payment per course
- Calculates salary based on number of courses

### 🔹 LabAssistant (Subclass)
- Extends StaffMember
- Attributes:
  - Hours worked
  - Hourly rate
- Calculates salary based on hours worked

### 🔹 UniversityPolicy (Final Class)
- Stores university-wide constants:
  - University name
  - Bonus rate
- Provides:
  - Policy display method
  - Bonus calculation method

### 🔹 Lab04Main (Main Class)
- Entry point of the program
- Creates objects of Lecturer and LabAssistant
- Displays:
  - Staff details
  - Individual payments
  - Total payment
  - Staff count

## ▶️ How to Run

### Using Maven:
mvn compile
mvn exec:java

### Using IDE:
1. Open project in IntelliJ / NetBeans / Eclipse
2. Run Lab04Main.java

## 📊 Sample Features
- Add staff members
- Calculate individual salaries
- Display total salary expenditure
- Count total staff members
- Apply university policies

## 🎯 Learning Outcomes
This project helps to understand:
- Abstract classes and method overriding
- Use of final and static keywords
- Real-world OOP modeling
- Code organization using Maven

## 📎 Notes
- Mavenproject1.java is empty and not used
- Bonus calculation exists but not applied in main logic
