# 💰 Expense Tracker - Backend API

A robust and scalable backend API for tracking personal expenses, managing budgets, and gaining insights into spending patterns.

## 📋 Table of Contents
- [Problem Statement](#-problem-statement)
- [Solution](#-solution)
- [Tech Stack](#-tech-stack)
- [Tools Used](#-tools-used)
- [Features](#-features)
- [Installation](#-installation)
- [API Endpoints](#-api-endpoints)
- [Future Scope](#-future-scope)
- [Contributing](#-contributing)
- [License](#-license)

## 🎯 Problem Statement

Managing personal finances can be challenging for individuals who struggle to:
- Track daily expenses across multiple categories
- Understand where their money is going each month
- Set and maintain budgets for different spending categories
- Generate meaningful insights from their spending patterns
- Access their financial data securely from multiple devices
- Categorize and organize expenses efficiently

Without a centralized system, people often lose track of their spending, leading to budget overruns and poor financial decisions.

## ✨ Solution

The Expense Tracker Backend provides a comprehensive RESTful API that enables users to:
- **Create and manage expenses** with detailed information including amount, category, date, and description
- **Set up budget limits** for different categories and receive notifications when approaching limits
- **Generate reports** with visual data representations of spending patterns
- **Secure authentication** to protect sensitive financial data
- **Real-time expense tracking** with instant updates across all devices
- **Advanced filtering and search** to quickly find specific transactions
- **Export financial data** in multiple formats for further analysis

## 🛠️ Tech Stack

### Core Technologies
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database for flexible data storage
- **Mongoose** - ODM for MongoDB

### Authentication & Security
- **JWT (JSON Web Tokens)** - Secure user authentication
- **bcrypt** - Password hashing
- **helmet** - Security headers
- **express-validator** - Input validation

### Additional Libraries
- **dotenv** - Environment variable management
- **cors** - Cross-origin resource sharing
- **morgan** - HTTP request logger
- **moment.js** - Date manipulation

## 🔧 Tools Used

- **VS Code** - Code editor
- **Postman** - API testing and documentation
- **MongoDB Atlas** - Cloud database hosting
- **Git & GitHub** - Version control
- **npm** - Package manager
- **Nodemon** - Development auto-restart
- **ESLint** - Code linting
- **Prettier** - Code formatting

## 🚀 Features

✅ User registration and authentication  
✅ CRUD operations for expenses  
✅ Category-based expense organization  
✅ Budget setting and tracking  
✅ Monthly/yearly expense reports  
✅ Advanced filtering by date, category, and amount  
✅ Data validation and error handling  
✅ Secure password storage  
✅ RESTful API architecture  

## 📦 Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/expense-tracker-backend.git
cd expense-tracker-backend
```

2. Install dependencies
```bash
npm install
```

3. Create a `.env` file in the root directory
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

4. Start the development server
```bash
npm run dev
```

5. The API will be running at `http://localhost:5000`

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Expenses
- `GET /api/expenses` - Get all expenses
- `GET /api/expenses/:id` - Get single expense
- `POST /api/expenses` - Create new expense
- `PUT /api/expenses/:id` - Update expense
- `DELETE /api/expenses/:id` - Delete expense

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create new category

### Reports
- `GET /api/reports/monthly` - Get monthly report
- `GET /api/reports/yearly` - Get yearly report

## 🔮 Future Scope

- 📊 **Advanced Analytics** - AI-powered spending insights and predictions
- 📱 **Mobile App Integration** - Dedicated iOS and Android applications
- 🔔 **Smart Notifications** - Budget alerts and unusual spending pattern detection
- 💳 **Bank Integration** - Automatic expense import from bank accounts
- 👥 **Shared Expenses** - Split bills and manage group expenses
- 🌐 **Multi-currency Support** - Handle expenses in different currencies with real-time conversion
- 📸 **Receipt Scanning** - OCR technology to extract data from receipt images
- 🎯 **Goal Setting** - Set and track savings goals
- 📈 **Investment Tracking** - Monitor investment portfolios alongside expenses
- 🔐 **Two-Factor Authentication** - Enhanced security with 2FA
- 📤 **Export Options** - PDF, Excel, and CSV export capabilities
- 🌙 **Recurring Expenses** - Automatic tracking of subscription and recurring payments
- 🏆 **Gamification** - Badges and achievements for meeting budget goals

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Ankur Prajapati**

💼 LinkedIn: [linkedin.com/in/ankur-prajapati-5618a1258](https://linkedin.com/in/ankur-prajapati-5618a1258)  
📧 Email: prajapatiankur37@gmail.com  
💻 GitHub: [github.com/ANKUR-PRAJAPATI](https://github.com/ANKUR-PRAJAPATI)

Project Link: [https://github.com/ANKUR-PRAJAPATI/expense-tracker-backend](https://github.com/ANKUR-PRAJAPATI/expense-tracker-backend)

---

Made with ❤️ and lots of ☕

## 🙏 Acknowledgments

* Kaggle for providing the dataset
* The open-source ML community
* Real estate data providers
* Contributors and reviewers

---

⭐ If you found this project helpful, please consider giving it a star!

📬 Feel free to reach out for collaborations or questions!
