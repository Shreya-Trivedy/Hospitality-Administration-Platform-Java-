# Hospitality Administration Platform (Java)

This project is a **Java-based hotel management system** designed to streamline day-to-day hotel operations. It supports functionalities such as:

- Managing and storing customer details  
- Room booking across four categories  
- Food ordering for specific rooms  
- Room cancellation (unbooking)  
- Generating and displaying customer bills  
- Viewing available rooms and their features  

The application is **menu-driven** and continues running until the user chooses to exit.  

---

## 🔹 Key Highlights
- **Persistent Data Storage**: Uses file handling to save hotel state (guest details, bookings, orders) when the program exits, and restores them upon restart.  
- **Multithreading**: File writing is handled in a separate thread, allowing smooth parallel execution.  
- **Robust Error Handling**: Custom user-defined exceptions prevent booking of already occupied rooms, while general exception handling ensures program stability.  

---

## 🔹 Concepts & Topics Applied
- Object-Oriented Programming (Classes, Objects, Inheritance)  
- Interfaces & Implementation  
- Collections (`ArrayList`)  
- File Handling with Objects  
- Multithreading  
- Exception Handling (including custom exceptions)  

---

## 🚀 How to Run
1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/Hospitality-Administration-Platform-Java.git
   cd Hospitality-Administration-Platform-Java
