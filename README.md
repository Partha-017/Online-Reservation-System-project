# 🚆 Online Railway Reservation System (Java)

## 📌 Project Overview

The **Online Railway Reservation System** is a console-based Java application designed to simulate a basic railway ticket reservation system.

It allows users to sign up, log in, book train tickets, view their journey details, and cancel reservations using a unique PNR (Passenger Name Record) number.

The application also includes predefined train information, automatic PNR generation, reservation management, and time-based greetings.

## ✨ Features

- **User Registration:** Create a new account using a unique Login ID and password.
- **User Login:** Authenticate users with their login credentials.
- **Train Reservation:** Book railway tickets by entering passenger and journey details.
- **Train Information:** Get train names based on the entered train number.
- **Automatic PNR Generation:** Generate a unique-looking six-digit PNR number with a PNR prefix.
- **Journey Details:** Display complete reservation information after successful booking.
- **Ticket Cancellation:** Cancel reservations using the PNR number.
- **Cancellation Confirmation:** Confirm or abort ticket cancellation.
- **Dynamic Greetings:** Display greetings according to the current time.
- **Multiple Reservations:** Manage multiple bookings during a program session.

## 🛠️ Technologies Used

- **Programming Language:** Java
- **Concepts:** Object-Oriented Programming (OOP)
- **Data Structures:**
  - HashMap
  - ArrayList
  - List
  - Iterator
- **Java Packages:**
  - `java.util.*`
  - `java.time.LocalTime`

## 📂 Project Structure

```text
Online-Railway-Reservation-System/
│
├── OnlineReservationSystem.java
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK 14 or above)
- VS Code, IntelliJ IDEA, Eclipse, or any Java-supported IDE.

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Online-Railway-Reservation-System.git
```

**Step 2: Navigate to the project directory**

```bash
cd Online-Railway-Reservation-System
```

**Step 3: Compile the Java program**

```bash
javac OnlineReservationSystem.java
```

**Step 4: Run the application**

```bash
java OnlineReservationSystem
```

## 🔑 Default Login Credentials

The application includes two predefined user accounts.

| Login ID | Password |
|---|---|
| Akash9008 | AKASHDAS@999a |
| Dip006 | DIP@9090d |

You can also create a new account using the Sign Up option.

## 🚆 Available Train Information

The application includes sample train information for train numbers 101–125.

| Train Number | Train Name |
|---|---|
| 101 | Rajdhani Express |
| 102 | Shatabdi Express |
| 103 | Duronto Express |
| 104 | Jan Shatabdi Express |
| 105 | Garib Rath Express |
| 106–125 | Other sample train names |

**Note:** Train names are predefined demonstration data and are not connected to live Indian Railways information.

## 📖 How to Use

### 1. Start the Application

Run the Java program to display the welcome screen.

### 2. Sign Up or Login

- Select **1** to create a new account.
- Select **2** to log in with an existing account.
- Select **3** to exit the application.

### 3. Access the Reservation Menu

After successful login, choose between:

- **Make Reservation:** Book a new train ticket.
- **Cancel Reservation:** Cancel an existing ticket using its PNR.
- **Exit:** Return to the main menu.

### 4. Make a Reservation

Enter the following information:

- Passenger Name
- Train Number
- Class Type (Sleeper, AC, etc.)
- Date of Journey
- Starting Station
- Destination Station

After successful booking, the system generates a PNR and displays the complete journey details.

### 5. Cancel a Reservation

1. Enter the PNR number.
2. View the reservation details.
3. Confirm cancellation by entering `yes`.
4. The reservation will be removed from the current session.

## 🧩 Main Classes and Methods

| Class / Method | Description |
|---|---|
| `OnlineReservationSystem` | Main class that runs the application. |
| `Reservation` | Stores passenger and journey information. |
| `signUp()` | Registers a new user. |
| `login()` | Authenticates user credentials. |
| `makeReservation()` | Creates a new train reservation. |
| `cancelReservation()` | Cancels an existing reservation. |
| `getTrainName()` | Returns a train name based on train number. |
| `getGreeting()` | Generates time-based greetings. |
| `display()` | Displays complete reservation details. |

## 🧠 Core Java Concepts Used

| Concept | Implementation |
|---|---|
| Classes & Objects | Reservation and OnlineReservationSystem |
| Encapsulation | Reservation data stored as class fields |
| HashMap | Stores user login credentials |
| ArrayList | Stores reservation records |
| Iterator | Searches and removes cancelled reservations |
| Random Class | Generates PNR numbers |
| Switch Statements | Handles menu options and train names |
| Do-While Loop | Maintains the application menus |
| Conditional Statements | Validates login and cancellation |
| Java Time API | Displays dynamic greetings |

## ⚠️ Limitations

- User accounts are stored in memory and are not permanently saved.
- Reservations are lost when the application terminates.
- Train information is based on predefined dummy data.
- PNR generation does not guarantee uniqueness.
- The application is not connected to the official IRCTC system.
- No real ticket booking, payment, or seat availability checking is performed.

## 🔮 Future Improvements

- Integrate MySQL for permanent data storage.
- Add live train schedules and availability information.
- Implement seat selection and availability checking.
- Add payment gateway integration.
- Generate downloadable railway tickets.
- Implement administrator login and management.
- Add a graphical user interface (GUI).
- Improve password security and input validation.

## 👨‍💻 Author

**Akash**

## 📄 License

This project is developed for educational purposes and Java programming practice.

---

⭐ If you find this project useful, consider giving it a star on GitHub!
