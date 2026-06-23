# 🏦 Cradix — AI-Powered Smart Banking System

**Cradix** is a smart banking web application that uses Artificial Intelligence (AI) to help banks decide whether to approve or reject loan applications. The system is built using Python (Flask) for the backend, MongoDB for the database, and a Machine Learning model for credit risk prediction.

> **Important:** The AI model does NOT directly approve or reject loans. It only gives a recommendation to the bank. The bank (admin) makes the final decision and provides a reason for it.

---

## 🎯 What Does This Project Do?

1. **Users** can register, login, submit KYC (identity verification), apply for loans, pay EMIs, and send money to other users.
2. **AI Model** checks the loan application and tells the bank whether the person is likely to repay the loan or not (with a percentage score and explanation).
3. **Bank Admin** reviews the AI's recommendation and decides to approve or reject the loan with a proper remark/reason.
4. **Users** can see both the AI recommendation and the bank's final decision with the bank's remark.

---

## 🧰 Technologies Used

- **Python** — Programming language
- **Flask** — Web framework (backend)
- **MongoDB** — Database to store all data
- **Scikit-learn** — Machine Learning model for credit risk prediction
- **SHAP** — Explains why the AI made a certain recommendation
- **Bootstrap 5** — For making the website look good
- **HTML/CSS/JavaScript** — Frontend (user interface)

---

## 📁 Folder Structure

```
Cradix/
│
├── app.py                  → Main file that runs the entire app
├── requirements.txt        → List of Python packages needed
├── reset_db.py             → Resets the database and creates admin account
├── README.md               → This file (project documentation)
│
├── model/
│   ├── model.pkl           → Trained AI model file
│   └── preprocessor.pkl    → Data preprocessor file
│
├── utils/
│   ├── auth_utils.py       → Login, registration, password functions
│   ├── model_utils.py      → AI model loading and prediction
│   ├── transaction_utils.py → Money transfers, EMI calculations
│   ├── notification_utils.py → User notification functions
│   └── scheduler_utils.py  → Background task to check overdue EMIs
│
├── templates/              → All HTML pages
│   ├── base.html           → Common layout for all pages
│   ├── login.html          → Login page (User/Admin role selector)
│   ├── register.html       → Registration page
│   ├── forgot_password.html → Forgot password page
│   ├── reset_password.html → Reset password page
│   ├── user_dashboard.html → User's main dashboard
│   ├── bank_dashboard.html → Admin's dashboard
│   └── profile.html        → User profile page
│
├── static/
│   ├── css/style.css       → All styling (dark theme)
│   ├── js/app.js           → JavaScript for interactions
│   └── uploads/            → Uploaded KYC photos
│
├── creditriskModel.ipynb   → Jupyter Notebook (how the model was trained)
├── train.csv               → Training data for the model
└── test.csv                → Testing data for the model
```

---

## 🚀 How to Run This Project

### Step 1: Install Python

Download and install Python 3.10 or above from [python.org](https://www.python.org/downloads/)

> Make sure to check **"Add Python to PATH"** during installation.

### Step 2: Install MongoDB

Download and install MongoDB Community Edition from [mongodb.com](https://www.mongodb.com/try/download/community)

> After installing, make sure MongoDB is running. On Windows, it usually starts automatically as a service.

### Step 3: Open Terminal / Command Prompt

Open a terminal (Command Prompt or PowerShell) and go to the project folder:

```bash
cd path/to/your/project/folder
```

### Step 4: Install Required Packages

Run this command to install all needed Python packages:

```bash
pip install -r requirements.txt
```

### Step 5: Setup the Database

Run this command to create the database and the default admin account:

```bash
python reset_db.py
```

This will show:
```
✓ Old database dropped
✓ Admin user created
✓ Bank account funded (₹100 Crore)
✓ Indexes created
✓ Password verification: PASS

Login: admin@cradix.com / Admin@123
```

### Step 6: Start the Application

```bash
python app.py
```

You will see:
```
✓ ML model loaded successfully
✓ EMI scheduler started
 * Running on http://127.0.0.1:5000
```

### Step 7: Open in Browser

Open your web browser and go to: **http://127.0.0.1:5000**

That's it! The app is running. 🎉

---

## 🔑 Login Details

### Admin Login
| Field | Value |
|-------|-------|
| Role | Select **Admin** on the login page |
| Email | `admin@cradix.com` |
| Password | `Admin@123` |

### User Login
- First, go to **Register** and create a new account
- Then login with **User** role selected

---

## 📖 How to Use

### As a User:

1. **Register** → Create an account with your name, email, phone, and password
2. **Login** → Select "User" role and login
3. **Submit KYC** → Upload your photo from the dashboard for identity verification
4. **Wait for KYC Approval** → Admin will verify your KYC
5. **Apply for Loan** → Fill the loan form with your personal and financial details
6. **Wait for Loan Decision** → The AI model gives a recommendation, and the bank makes the final decision
7. **View Loan Details** → Click "View Details" button to see full breakdown
8. **Pay EMI** → Once the loan is disbursed, pay monthly EMIs from your dashboard
9. **Send Money** → Transfer money to other Cradix users
10. **Profile** → Click your profile avatar in the top-right corner to view/edit your profile

### As an Admin (Bank):

1. **Login** → Select "Admin" role and use the admin credentials
2. **Verify KYC** → Go to the KYC Requests tab → Approve or reject user documents
3. **Review Loans** → Go to the 🧠 Loan Review tab → See the AI's recommendation (approve/reject with probability and explanation) → Click Approve or Reject and enter your remark
4. **Disburse Loans** → Go to the Disbursement tab → Send approved loan money to user accounts
5. **Monitor** → View all loans and transactions in the other tabs

---

## 🔄 How the Loan System Works

```
User fills loan form
        ↓
AI Model checks the application
        ↓
AI gives recommendation:
  • APPROVE or REJECT
  • Default probability (e.g., 23%)
  • Explanation (why approve/reject)
  • Top risk factors
        ↓
Loan status becomes: PENDING REVIEW
        ↓
Bank Admin reviews AI recommendation
        ↓
Admin clicks APPROVE or REJECT
  • Enters a remark (reason for decision)
        ↓
If Approved → Admin disburses the loan → Money goes to user's account
If Rejected → User gets notification with the bank's reason
        ↓
User pays EMIs every month until loan is fully repaid
```

---

## ✨ Features List

### User Features
- Register and login (with role-based selection)
- Forgot password (email-based reset link)
- Password show/hide toggle (eye button)
- KYC photo upload
- Apply for loan (16 input fields)
- View loan details (complete summary in a popup)
- Pay EMI (monthly payment)
- Pay full remaining amount at once
- Send money to other users
- View transaction history
- Get notifications for all actions
- Edit profile (name, phone)
- Change password

### Admin Features
- Separate admin login
- KYC verification (approve/reject with remarks)
- Loan review with AI recommendation display
- Approve or reject loans with mandatory remark
- Disburse approved loans
- View all loans (with AI prediction and bank decision columns)
- Monitor all transactions

### AI Features
- Credit risk prediction using machine learning
- Default probability score
- SHAP-based explanations (why the AI recommends approve/reject)
- Top risk factors highlighted

### Security Features
- Passwords are encrypted (hashed) before storing
- Password reset uses secure tokens (expire in 30 minutes)
- Admin and user roles are separated
- All inputs are validated on the server side

---

## ⚙️ Settings You Can Change

### In `app.py`:
| Setting | Current Value | What It Does |
|---------|--------------|--------------|
| `ANNUAL_INTEREST_RATE` | 10.5% | Interest rate for all loans |
| `MAX_CONTENT_LENGTH` | 5 MB | Maximum file upload size for KYC photos |
| Bank starting balance | ₹100 Crore | Initial money in the bank account |

### Environment Variables (Optional):
| Variable | Default | What It Does |
|----------|---------|--------------|
| `SECRET_KEY` | Auto-generated | Secret key used for session security |
| `MONGO_URI` | `mongodb://localhost:27017/` | MongoDB connection address |

---

## 📦 Database Collections (Tables)

| Collection Name | What It Stores |
|-----------------|---------------|
| `users` | All user accounts (name, email, password, balance, KYC status) |
| `bank_account` | Bank's total money |
| `kyc_requests` | KYC photo submissions and their status |
| `loan_applications` | Loan data — AI prediction + bank decision + loan details |
| `transactions` | All money movements (EMIs, transfers, disbursements) |
| `notifications` | User notifications |
| `password_resets` | Password reset tokens |

---

## 📋 All Pages in the App

| Page | URL | Who Can Access |
|------|-----|----------------|
| Login | `/login` | Everyone |
| Register | `/register` | Everyone |
| Forgot Password | `/forgot-password` | Everyone |
| Reset Password | `/reset-password/<token>` | Everyone (with valid token) |
| User Dashboard | `/dashboard` | Logged in users |
| User Profile | `/profile` | Logged in users |
| Admin Dashboard | `/admin/dashboard` | Admin only |

---

## ❓ Common Issues

### "Can't login as admin"
→ Run `python reset_db.py` to recreate the admin account, then restart the app with `python app.py`

### "MongoDB not connecting"
→ Make sure MongoDB is installed and running. On Windows, check Services → MongoDB

### "Module not found" error
→ Run `pip install -r requirements.txt` to install all packages

### "Model loading failed"
→ Make sure the `model/model.pkl` and `model/preprocessor.pkl` files exist in the project folder

---

## 👨‍💻 Built With

- **Python 3.10+** with **Flask 3.1.3**
- **MongoDB** with **PyMongo 4.16.0**
- **Scikit-learn 1.8.0** for the AI model
- **SHAP 0.50.0** for AI explanations
- **Bootstrap 5.3** for the user interface
- **APScheduler 3.11.2** for background tasks

---

<p align="center">
  <strong>Cradix — Credit Decoded. Decisions Explained.</strong>
</p>
