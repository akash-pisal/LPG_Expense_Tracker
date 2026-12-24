# LPG Expense Tracker

A simple and user-friendly **LPG Expense Tracker** web application built using Python Flask, HTML, CSS, JavaScript and Bootstrap.

This project helps manage LPG customer refill records, customer information and refill details through an interactive web interface.

## 🚀 Project Overview

The LPG Expense Tracker is designed to maintain customer LPG refill records efficiently. Users can add, update, edit, delete and export customer refill information into PDF format.

## ✨ Features

- **Add Expense:** Add new LPG customer refill records.
- **Update Expense:** Update existing customer information.
- **Edit Records:** Edit previously entered records.
- **Delete Records:** Delete individual customer records.
- **Delete All Records:** Clear all records from the table.
- **Customer Information:** Store customer name, address and mobile number.
- **Refill Number Validation:** Validates exactly 6 digits.
- **OTP Validation:** Validates exactly 4 digits.
- **Mobile Number Validation:** Validates exactly 10 digits.
- **Date Management:** Display dates in DD-MM-YYYY format.
- **PDF Export:** Export customer refill records into PDF.
- **Responsive Interface:** Bootstrap-based user interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Python web framework |
| HTML5 | Web page structure |
| CSS3 | Styling |
| JavaScript | Dynamic functionality |
| Bootstrap 5 | Responsive UI |
| jsPDF | PDF generation |
| jsPDF AutoTable | PDF table formatting |

## 📁 Project Structure

```text
LPG_Expense_Tracker/
│
├── app.py
│
├── templates/
│   └── index.html
│
└── README.md
```

**Note:** The folder must be named `templates` (plural) because Flask uses `render_template("index.html")`.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open Project Folder

```bash
cd LPG_Expense_Tracker
```

### 3. Create Virtual Environment

```bash
py -m venv venv
```

### 4. Activate Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Flask

```bash
pip install flask
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000/
```

## 📋 Application Modules

1. Customer Details Management
2. LPG Refill Management
3. Refill Number Validation
4. OTP Validation
5. Mobile Number Validation
6. Record Editing and Updating
7. Record Deletion
8. PDF Report Generation

## 📄 PDF Export

The application uses jsPDF and jsPDF AutoTable to generate PDF reports containing customer refill records.

Generated PDF filename:

```text
LPG_Expense_Tracker.pdf
```

## 🔮 Future Enhancements

- MySQL Database Integration
- User Login and Registration
- Admin Dashboard
- Customer Management
- LPG Booking Management
- Monthly Expense Reports
- Search and Filter Records
- Secure User Authentication
- Online Data Backup

## 👨‍💻 Developer

**Project Name:** LPG Expense Tracker

**Project Type:** Web-Based Application

**Backend:** Python Flask

**Frontend:** HTML, CSS, JavaScript and Bootstrap

---

⭐ If you find this project useful, don't forget to star the repository!

**LPG Expense Tracker – Making LPG Record Management Simple and Efficient.**