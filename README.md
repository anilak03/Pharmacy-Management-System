# 💊 Pharmacy Management System

## Project Overview

The Pharmacy Management System is a desktop-based application developed using Python and Tkinter. It helps pharmacy staff manage drug information, monitor available drug quantities, handle sales transactions, and maintain sales records through a simple graphical user interface (GUI).

The system provides basic pharmacy management operations in an organized and user-friendly environment.

##  Features

- **Add Drug:** Register new drugs with their details.
- **Delete Drug:** Remove drugs from the system.
- **Update Drug:** Update existing drug prices.
- **Search Drug:** Search for drugs by name.
- **Clear Screen:** Clear all input fields.
- **List Available Drugs:** Display all registered drugs.
- **Record Sales:** Record drug sales and automatically reduce available quantities.
- **Sales History:** View previously recorded sales.
- **Save to File:** Save drug information in JSON format.
- **Load from File:** Restore saved drug information.
- **Exit:** Close the application.

## 🛠️ Technologies Used

- Python 3
- Tkinter (GUI Development)
- JSON (Data Storage)

## 📂 Project Structure

```text
Pharmacy-Management-System/
│
├── Pharmacy managment system.py
└── README.md
```

## ⚙️ Requirements

- Python 3.x
- Tkinter
- Git (for cloning the repository)

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anilak03/Pharmacy-Management-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Pharmacy-Management-System
```

### 3. Install Tkinter

For Kali Linux:

```bash
sudo apt update
sudo apt install python3-tk -y
```

### 4. Run the Application

```bash
python3 pharmacy.py
```

## 🖥️ Application Interface

The application provides a graphical interface with:

- Drug information input fields.
- Drug management buttons.
- Sales transaction functionality.
- Drug inventory listing.
- Sales history window.

## 📊 Drug Information

The system stores the following drug information:

| Field | Description |
|---|---|
| Drug Name | Name of the medicine |
| Drug Price | Price of the medicine |
| Drug Quantity | Available quantity |
| Drug Category | Category of the medicine |
| Validity Duration | Expiration validity duration in years |
| Batch Number | Drug batch identification number |

## 💾 Data Storage

The application uses Python lists to manage drug and sales information during execution. Drug information can also be saved to and loaded from JSON files using the built-in file operations.

**Note:** The application currently uses temporary in-memory storage for sales history.

## 🔮 Future Improvements

- Add a database such as SQLite or MySQL.
- Implement user authentication and authorization.
- Add automatic expiration-date alerts.
- Generate sales reports and invoices.
- Calculate total sales revenue.
- Improve input validation.
- Add a more modern graphical interface.

## 👨‍💻 Author

Kalkidan Geleta

## 📄 License

This project is developed for educational purposes.