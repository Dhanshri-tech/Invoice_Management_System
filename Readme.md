# 📄 Invoice Management System

A user-based Invoice Management System where users can generate, manage, and track invoices. Each user's buyers (clients) are stored separately, enabling personalized records and a clean dashboard.

## ✨ Features

- 🔐 **User Authentication**
  - Sign Up and Login with secure password hashing (bcrypt)
  - Unique username and email required

- 🧾 **Invoice Generation**
  - Automatically generates unique 6-digit Invoice ID
  - Tracks Pending vs Paid invoices
  - Displays invoice statistics with dynamic charts

- 👥 **Client (Buyer) Management**
  - Stores buyer info **user-wise**
  - Tracks how many invoices a buyer has received
  - Automatically upgrades buyer status to **VIP** if purchases exceed 20

- 📊 **Dashboard**
  - Visual charts (bar, pie) for quick analytics
  - Total paid vs pending overview

## 🛠️ Tech Stack

- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Backend**: Node.js, Express
- **Database**: MongoDB with Mongoose
- **Charts**: Custom chart logic (you can replace with Chart.js)

## 📂 Folder Structure
project 2b/
│
├── node_modules/
│
├── public/ # Frontend files
│ ├── index.html # Main HTML file
│ ├── pract.html # Extra/testing HTML (optional)
│ ├── script.js # Main JS file (handlers, fetch calls)
│ ├── script1.js # (Optional - backup or old code)
│ ├── edited.css # App styling
│ ├── logo.jpg # App logo
│ ├── background-.jpg # Background images used in login/signup
│ 
│
|
│
├── server.js # Main server code (Express app)
├── package.json # NPM dependencies and scripts
├── package-lock.json # Auto-generated lock file
├── Readme.md # This file



## 📌 Important Functional Notes

- Buyer records are stored **only** after an invoice is generated.
- `buyerEmail + userEmail` is used as a unique combination in the DB.
- Each user sees **only their buyers** and **only their invoices**.
- Charts auto-update after every invoice action.

## ⚙️ Setup Instructions

1. **Clone the repo**
```bash
git clone https://github.com/yourusername/invoice-management.git
cd invoice-management

🔮 Future Enhancements:

📤 Export to PDF
Enable users to download and share invoices as PDFs using tools like jsPDF.

📧 Email Integration
Automatically email invoices to buyers using Nodemailer.

📊 Advanced Charting
Use Chart.js or D3.js for richer, interactive dashboards.

🔎 Search & Filter Options
Add filters for buyers, dates, status, and amount ranges for easier data handling.

🔐 JWT-Based Authentication
Secure APIs and enable scalable authentication with JSON Web Tokens.

🧾 Invoice Templates
Let users choose from multiple invoice layout designs.

👨‍💼 Admin Panel
Add an admin interface to manage users and monitor system usage.

🌍 Multi-user Roles
Introduce different roles like Admin, Manager, and Viewer for access control.

🔁 Recurring Invoices
Support auto-generation of invoices at regular intervals.

🧠 AI Insights (Future Scope)
Analyze invoice and buyer data to give smart business recommendations.

## 🙌 Acknowledgements

Thanks to all open-source tools and libraries that made this project possible.

# 🚀 Contributors:
  Dhanshri Dhawale
  Ishaan Nandoskar
  Sharan Hegde
  Soham Dhuri
  