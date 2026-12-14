# Train Seat Reservation and Pricing System

## Project Overview

The **Train Seat Reservation and Pricing System** is a console-based application developed using **MASM x86 Assembly Language** and the **Irvine32 library** in Microsoft Visual Studio.

The purpose of this project is to manage train seat reservations through a simple menu-driven interface. Users can view seat availability, book tickets, cancel reservations, check ticket details, search for reservations, and generate a revenue report.

The system manages 40 seats divided into three travel classes, each with a different ticket price. It also maintains passenger information, ticket numbers, reservation status, and total revenue.

## Features

- **View Available Seats:** Displays all 40 seats and their current reservation status.
- **Book Ticket:** Allows users to select a travel class, choose an available seat, and enter a passenger name.
- **Automatic Ticket Generation:** Assigns a unique ticket number to each successful reservation.
- **Cancel Reservation:** Cancels an existing booking and updates the seat availability, ticket count, and revenue.
- **View Ticket Details:** Displays reservation information using a ticket number.
- **Search Reservation:** Searches for a reservation using either a ticket number or seat number.
- **Revenue Report:** Displays the total number of tickets sold and the total revenue collected.
- **Operation Continuation:** Allows users to repeat an operation or return to the main menu.

## Seat Classes and Pricing

The system contains 40 seats divided into the following categories:

| Class | Seat Range | Ticket Price |
|---|---|---:|
| Economy | 1–20 | Rs. 1,500 |
| Business | 21–32 | Rs. 2,500 |
| First Class | 33–40 | Rs. 4,000 |

Each seat can have only one active reservation at a time.

## Technologies Used

- **MASM:** Microsoft Macro Assembler for x86 Assembly Language.
- **Irvine32 Library:** Used for console input/output and other assembly programming operations.
- **Microsoft Visual Studio:** Used as the development and execution environment.

## Assembly Language Concepts Used

This project demonstrates the practical implementation of several Assembly Language concepts:

- Procedures and procedure calls
- Registers and memory addressing
- Arrays and indexed addressing
- Loops and conditional jumps
- Arithmetic operations
- Data declarations and memory management
- Console input and output
- String handling

## How the System Works

1. The program displays a main menu containing all available operations.
2. The user selects an operation by entering its corresponding menu number.
3. The system performs the selected operation and validates the entered information.
4. For a successful booking, the system stores the passenger name, ticket number, and reservation status.
5. When a reservation is cancelled, the seat becomes available again and the revenue is adjusted.
6. After an operation, the user can repeat the same operation or return to the main menu.
7. The user can exit the program through the Exit option.

## How to Run the Project

### Requirements

- Windows operating system
- Microsoft Visual Studio with MASM support
- Irvine32 library properly configured
- MASM assembler and linker

### Steps

1. Clone or download this repository.
2. Open the project in Microsoft Visual Studio.
3. Make sure the Irvine32 library is properly configured.
4. Open the MASM source file.
5. Build the project.
6. Run the executable to start the reservation system.

## Project Scope and Limitations

- The system supports a fixed number of 40 seats.
- Seat classes and ticket prices are predefined.
- Reservation information is maintained during program execution.
- The project uses a console-based interface.
- It is an educational project focused on Assembly Language programming concepts.

## Acknowledgment

This project was developed as part of learning and practicing **Computer Organization and Assembly Language (COAL)** concepts. AI-assisted tools, including ChatGPT by OpenAI, were used for learning support, understanding programming concepts, and debugging assistance. The code was reviewed and tested during development.

## Author

Developed as a student project using MASM x86 Assembly Language and the Irvine32 library.
