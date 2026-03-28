# 💰 Personal Finance Tracker

A Python-based **Personal Finance Tracker** that helps you record, analyze, and visualize your income and expenses using **Pandas** and **Matplotlib**.

---

## 🚀 Features

* ✅ Add income and expense transactions
* 📅 Filter transactions by date range
* 📊 View summary (total income, expenses, net savings)
* 📈 Visualize income vs expenses over time
* 💾 Data stored in a CSV file

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas (data analysis)
* Matplotlib (data visualization)
* CSV file handling
* datetime module

---

## 📂 Project Structure

```
project/
│
├── main.py                # Main application
├── data_entry.py          # Handles user input
├── finance_data.csv       # Stores transaction data
└── README.md
```

---

## ⚙️ Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/your-username/finance-tracker.git
cd finance-tracker
```

2. Create a virtual environment (optional but recommended):

```bash
python -m venv venv
```

3. Activate the virtual environment:

* Windows:

```bash
venv\Scripts\activate
```

* Mac/Linux:

```bash
source venv/bin/activate
```

4. Install dependencies:

```bash
pip install pandas matplotlib
```

---

## ▶️ How to Run

Run the main file:

```bash
python main.py
```

---

## 🧾 How It Works

### ➤ Add Transaction

* Enter:

  * Date (dd-mm-yyyy)
  * Amount
  * Category (Income / Expense)
  * Description

---

### ➤ View Transactions

* Enter a **start date** and **end date**
* The program will:

  * Display filtered transactions
  * Show summary:

    * Total Income
    * Total Expense
    * Net Savings

---

### ➤ Visualization

* Option to plot:

  * Income vs Expense over time
* Uses **Matplotlib** to generate graphs

---

## 📊 Example Output

```
Transactions from 01-01-2024 to 31-01-2024

date        amount  category  description
01-01-2024  500.00  Income    Salary
05-01-2024  100.00  Expense   Food

Summary:
Total Income: $500.00
Total Expense: $100.00
Net Savings: $400.00
```

---

## 🧠 Key Concepts Used

* File handling (CSV)
* Object-Oriented Programming (OOP)
* Data filtering with Pandas
* Date manipulation with datetime
* Data visualization

---

## 📈 Future Improvements

* Add GUI interface (Tkinter or Web App)
* Export reports as PDF
* Add categories charts (pie chart)
* User authentication system

---

## 👨‍💻 Author

* **Your Name**
* GitHub: https://github.com/your-username

---

## 📜 License

This project is open-source and available under the MIT License.
