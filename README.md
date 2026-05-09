<div align="center">

```
██╗    ██╗ █████╗ ██╗     ██╗     ███████╗████████╗
██║    ██║██╔══██╗██║     ██║     ██╔════╝╚══██╔══╝
██║ █╗ ██║███████║██║     ██║     █████╗     ██║   
██║███╗██║██╔══██║██║     ██║     ██╔══╝     ██║   
╚███╔███╔╝██║  ██║███████╗███████╗███████╗   ██║   
 ╚══╝╚══╝ ╚═╝  ╚═╝╚══════╝╚══════╝╚══════╝   ╚═╝   

 ██████╗ ███████╗ █████╗  ██████╗████████╗    ███╗   ██╗ █████╗ ████████╗██╗██╗   ██╗███████╗
 ██╔══██╗██╔════╝██╔══██╗██╔════╝╚══██╔══╝    ████╗  ██║██╔══██╗╚══██╔══╝██║██║   ██║██╔════╝
 ██████╔╝█████╗  ███████║██║        ██║       ██╔██╗ ██║███████║   ██║   ██║██║   ██║█████╗  
 ██╔══██╗██╔══╝  ██╔══██║██║        ██║       ██║╚██╗██║██╔══██║   ██║   ██║╚██╗ ██╔╝██╔══╝  
 ██║  ██║███████╗██║  ██║╚██████╗   ██║       ██║ ╚████║██║  ██║   ██║   ██║ ╚████╔╝ ███████╗
 ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝   ╚═╝       ╚═╝  ╚═══╝╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═══╝  ╚══════╝
```

### 💳 Your money. Your phone. Your rules. — A full-stack mobile wallet built with React Native & Expo.

<br/>

[![React Native](https://img.shields.io/badge/React_Native-Mobile-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-SDK-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-REST_API-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)

<br/>

[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-100%25-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/aarav12e/Wallet_ReactNative_App)
[![Android](https://img.shields.io/badge/Android-✅_Supported-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://reactnative.dev/)
[![iOS](https://img.shields.io/badge/iOS-✅_Supported-000000?style=for-the-badge&logo=apple&logoColor=white)](https://reactnative.dev/)

<br/>

[![Stars](https://img.shields.io/github/stars/aarav12e/Wallet_ReactNative_App?style=for-the-badge&color=FFD700&logo=github)](https://github.com/aarav12e/Wallet_ReactNative_App/stargazers)
[![Commits](https://img.shields.io/badge/Commits-8-blueviolet?style=for-the-badge)](https://github.com/aarav12e/Wallet_ReactNative_App/commits/main)
[![Monorepo](https://img.shields.io/badge/Structure-Monorepo-FF6B35?style=for-the-badge)](https://github.com/aarav12e/Wallet_ReactNative_App)
[![Expo Go](https://img.shields.io/badge/Launch_via-Expo_Go-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/go)

</div>

---

## 💼 What is This?

**Wallet React Native App** is a full-stack mobile wallet application that lets users manage and track their finances right from their phone. Built with a React Native + Expo frontend and a Node.js + Express backend, it provides secure balance management, complete transaction history, and a clean, intuitive UI — all accessible via Expo Go on any device.

> *Send. Receive. Track. Repeat.*

---

## 📱 App UI — Card Preview

```
  ┌──────────────────────────────────┐     ┌──────────────────────────────────┐
  │  💼  My Wallet          ⚙️       │     │  ←  Send Money                   │
  │                                  │     │                                  │
  │  ┌────────────────────────────┐  │     │  ┌────────────────────────────┐  │
  │  │  ░░░░░░░░░░░░░░░░░░░░░░░  │  │     │  │  To: Recipient Name        │  │
  │  │                           │  │     │  └────────────────────────────┘  │
  │  │  AVAILABLE BALANCE        │  │     │                                  │
  │  │  ₹ 24,500.00              │  │     │  ┌────────────────────────────┐  │
  │  │                           │  │     │  │  Amount: ₹ ___._           │  │
  │  │  ████████░░░░░░░░░░░░░░░  │  │     │  └────────────────────────────┘  │
  │  │  **** **** **** 4291      │  │     │                                  │
  │  └────────────────────────┘  │  │     │  ┌────────────────────────────┐  │
  │                                  │     │  │  Note (optional)            │  │
  │  ┌────────┐ ┌────────┐           │     │  └────────────────────────────┘  │
  │  │ 📤 Send│ │ 📥 Recv│           │     │                                  │
  │  └────────┘ └────────┘           │     │       [ Confirm Send ]           │
  │  ┌────────┐ ┌────────┐           │     │                                  │
  │  │📋 Hist │ │ + Add  │           │     └──────────────────────────────────┘
  │  └────────┘ └────────┘           │
  └──────────────────────────────────┘
        HOME / WALLET SCREEN                      SEND MONEY SCREEN

  ┌──────────────────────────────────┐     ┌──────────────────────────────────┐
  │  ←  Transaction History   🔍     │     │  ←  Add Funds                    │
  │                                  │     │                                  │
  │  ┌────────────────────────────┐  │     │  Choose Payment Method:          │
  │  │ 📤 Sent to Rahul           │  │     │                                  │
  │  │    ₹ -500.00    Today 2pm  │  │     │  ┌────────────────────────────┐  │
  │  ├────────────────────────────┤  │     │  │  💳 UPI / Bank Transfer    │  │
  │  │ 📥 Received from Priya     │  │     │  └────────────────────────────┘  │
  │  │    ₹ +1200.00   Yesterday  │  │     │  ┌────────────────────────────┐  │
  │  ├────────────────────────────┤  │     │  │  🏦 Net Banking            │  │
  │  │ 📤 Sent to Rohan           │  │     │  └────────────────────────────┘  │
  │  │    ₹ -250.00    2 days ago │  │     │                                  │
  │  ├────────────────────────────┤  │     │  Amount: ₹ ____                  │
  │  │ 📥 Added Funds             │  │     │                                  │
  │  │    ₹ +5000.00   3 days ago │  │     │       [ Add to Wallet ]          │
  │  └────────────────────────────┘  │     │                                  │
  └──────────────────────────────────┘     └──────────────────────────────────┘
         TRANSACTION HISTORY                       ADD FUNDS SCREEN
```

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 💰 **Wallet Dashboard** | Clean home screen showing current balance with card UI |
| 📤 **Send Money** | Transfer funds to another user by name/ID |
| 📥 **Receive Money** | Accept incoming transfers with real-time balance update |
| ➕ **Add Funds** | Top up wallet balance via deposit flow |
| 📋 **Transaction History** | Full log of all credits and debits with timestamps |
| 🔍 **Search Transactions** | Filter transaction history by keyword or date |
| 🔐 **Secure Auth** | User authentication with JWT tokens |
| 🔄 **Live Balance Sync** | Balance updates reflected instantly from backend |
| 📱 **Cross-Platform** | Runs on Android & iOS from one JavaScript codebase |
| ⚡ **Expo Go Ready** | Launch instantly — no build required, just scan QR |

---

## 🏗️ Full-Stack Architecture

```mermaid
flowchart TD
    A([📱 Expo Go\nAndroid / iOS]) --> B[React Native\nMobile App]

    B -->|Auth Request\nJWT Token| C[Express REST API\nNode.js Backend]
    B -->|Balance / Transactions| C
    B -->|Send / Receive / Add| C

    C --> D{Route Handler}
    D --> E[🔐 Auth Routes\n/api/auth]
    D --> F[💰 Wallet Routes\n/api/wallet]
    D --> G[📋 Transaction Routes\n/api/transactions]

    E & F & G --> H[(MongoDB\nDatabase)]
    H -->|User Data| E
    H -->|Balance State| F
    H -->|Transaction Logs| G

    style A fill:#000020,color:#fff,stroke:#fff
    style B fill:#61DAFB,color:#000,stroke:none
    style C fill:#339933,color:#fff,stroke:none
    style H fill:#47A248,color:#fff,stroke:none
    style D fill:#1a1a1a,color:#FFD700,stroke:#FFD700
```

---

## 📂 Monorepo Structure

```
Wallet_ReactNative_App/               ← Monorepo Root
│
├── 📂 mobile/                        ← React Native Frontend
│   ├── 📂 assets/                    ← Icons, splash, images
│   ├── 📂 src/
│   │   ├── 📂 screens/
│   │   │   ├── HomeScreen.jsx        ← Wallet dashboard + balance card
│   │   │   ├── SendMoneyScreen.jsx   ← Fund transfer flow
│   │   │   ├── AddFundsScreen.jsx    ← Deposit / top-up flow
│   │   │   ├── HistoryScreen.jsx     ← Transaction log list
│   │   │   ├── LoginScreen.jsx       ← Auth entry screen
│   │   │   └── RegisterScreen.jsx    ← New user sign up
│   │   │
│   │   ├── 📂 components/
│   │   │   ├── BalanceCard.jsx       ← Card UI showing balance
│   │   │   ├── TransactionItem.jsx   ← Individual transaction row
│   │   │   ├── ActionButton.jsx      ← Send / Receive / Add buttons
│   │   │   └── Navbar.jsx            ← Bottom tab navigation bar
│   │   │
│   │   ├── 📂 api/
│   │   │   └── walletApi.js          ← Axios instance + all API calls
│   │   │
│   │   ├── 📂 context/
│   │   │   └── AuthContext.jsx       ← Global auth state + JWT storage
│   │   │
│   │   └── 📂 navigation/
│   │       └── AppNavigator.js       ← React Navigation stack + tabs
│   │
│   ├── App.js                        ← Expo entry point
│   ├── app.json                      ← Expo config
│   └── package.json
│
├── 📂 backend/                       ← Node.js / Express Backend
│   ├── 📂 config/
│   │   └── db.js                     ← MongoDB connection
│   │
│   ├── 📂 middleware/
│   │   └── authMiddleware.js         ← JWT verification
│   │
│   ├── 📂 models/
│   │   ├── User.js                   ← User schema (name, email, balance)
│   │   └── Transaction.js            ← Transaction schema (type, amount, ts)
│   │
│   ├── 📂 routes/
│   │   ├── auth.js                   ← /register, /login, /me
│   │   ├── wallet.js                 ← /balance, /add-funds, /send
│   │   └── transactions.js           ← /history, /search
│   │
│   ├── index.js                      ← Express app entry point
│   └── package.json
│
└── README.md
```

---

## 🔄 Transaction Flow Pipeline

```
  👤 USER ACTION: "Send ₹500 to Rahul"
          │
          ▼
  ┌──────────────────────────────────────────────────────┐
  │  Mobile App                                          │
  │  ① User fills: recipient + amount                    │
  │  ② Confirm button pressed                            │
  │  ③ Axios POST /api/wallet/send                       │
  │     Header: Authorization: Bearer <JWT>              │
  └─────────────────────┬────────────────────────────────┘
                        │ HTTP Request
                        ▼
  ┌──────────────────────────────────────────────────────┐
  │  Backend (Express)                                   │
  │  ④ JWT middleware verifies sender token              │
  │  ⑤ Find sender account in MongoDB                    │
  │  ⑥ Check: sender.balance >= amount ?                 │
  │     ├── ❌ NO  → 400: "Insufficient balance"        │
  │     └── ✅ YES → Continue                           │
  │  ⑦ Atomic update:                                    │
  │     sender.balance   -= amount                       │
  │     receiver.balance += amount                       │
  │  ⑧ Create Transaction record (both sides)            │
  │  ⑨ Return updated balance + txn ID                   │
  └─────────────────────┬────────────────────────────────┘
                        │ JSON Response
                        ▼
  ┌──────────────────────────────────────────────────────┐
  │  Mobile App                                          │
  │  ⑩ Update local balance state                       │
  │  ⑪ Navigate to success screen                       │
  │  ⑫ Transaction added to history list                │
  └──────────────────────────────────────────────────────┘
```

---

## 🔐 Auth Flow

```
  📱 Register / Login
          │
          ▼
  POST /api/auth/register  OR  POST /api/auth/login
  { name, email, password }        { email, password }
          │
          ▼
  ┌─────────────────────────────────┐
  │  Backend validates credentials  │
  │  Password hashed (bcrypt)       │
  │  JWT generated (7-day expiry)   │
  └──────────────┬──────────────────┘
                 │
                 ▼
  ✅  { token: "eyJhbGci..." }
                 │
                 ▼
  📱  AuthContext stores JWT
      AsyncStorage persists it
                 │
                 ▼
  🔒  All future requests:
      Authorization: Bearer <token>
```

---

## 🛠️ Tech Stack

### 📱 Mobile (`/mobile`)

| Technology | Purpose |
|-----------|---------|
| ![React Native](https://img.shields.io/badge/-React_Native-61DAFB?logo=react&logoColor=black&style=flat-square) | Cross-platform mobile UI framework |
| ![Expo](https://img.shields.io/badge/-Expo_SDK-000020?logo=expo&logoColor=white&style=flat-square) | Build toolchain, dev server, QR launch |
| ![React Navigation](https://img.shields.io/badge/-React_Navigation_v6-6B48FF?style=flat-square) | Stack + tab based screen navigation |
| ![Axios](https://img.shields.io/badge/-Axios-5A29E4?logo=axios&logoColor=white&style=flat-square) | HTTP client for backend API calls |
| ![AsyncStorage](https://img.shields.io/badge/-AsyncStorage-FF6B35?style=flat-square) | Persistent JWT token storage on device |
| ![React Context](https://img.shields.io/badge/-React_Context_API-61DAFB?logo=react&logoColor=black&style=flat-square) | Global auth state management |

### ⚙️ Backend (`/backend`)

| Technology | Purpose |
|-----------|---------|
| ![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white&style=flat-square) | JavaScript server runtime |
| ![Express](https://img.shields.io/badge/-Express.js-000?logo=express&logoColor=white&style=flat-square) | REST API routing + middleware |
| ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white&style=flat-square) | NoSQL cloud database |
| ![Mongoose](https://img.shields.io/badge/-Mongoose-880000?style=flat-square) | Schema modeling + validation |
| ![JWT](https://img.shields.io/badge/-JWT-000?logo=jsonwebtokens&logoColor=pink&style=flat-square) | Stateless token authentication |
| ![bcrypt](https://img.shields.io/badge/-bcrypt-FF4154?style=flat-square) | Password hashing |
| ![CORS](https://img.shields.io/badge/-CORS-2496ED?style=flat-square) | Cross-origin request handling |
| ![dotenv](https://img.shields.io/badge/-dotenv-ECD53F?logo=dotenv&logoColor=black&style=flat-square) | Environment variable management |

---

## 📊 Data Models

### User Schema
```javascript
// backend/models/User.js
const UserSchema = new mongoose.Schema({
    name:      { type: String, required: true },
    email:     { type: String, required: true, unique: true },
    password:  { type: String, required: true },   // bcrypt hashed
    balance:   { type: Number, default: 0 },
    createdAt: { type: Date, default: Date.now }
});
```

### Transaction Schema
```javascript
// backend/models/Transaction.js
const TransactionSchema = new mongoose.Schema({
    sender:    { type: mongoose.Schema.Types.ObjectId, ref: "User" },
    receiver:  { type: mongoose.Schema.Types.ObjectId, ref: "User" },
    amount:    { type: Number, required: true },
    type:      { type: String, enum: ["send", "receive", "deposit"] },
    note:      { type: String },
    createdAt: { type: Date, default: Date.now }
});
```

---

## 📡 API Endpoints

> Base URL (Local): `http://localhost:5000`

### Auth

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Create a new user account |
| `POST` | `/api/auth/login` | Login and receive JWT token |
| `GET` | `/api/auth/me` | Get current user profile (auth required) |

### Wallet

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/wallet/balance` | Get current balance (auth required) |
| `POST` | `/api/wallet/add-funds` | Deposit funds to wallet |
| `POST` | `/api/wallet/send` | Send money to another user |

### Transactions

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/transactions/history` | Full transaction history |
| `GET` | `/api/transactions/search?q=` | Search transactions by keyword |

---

## ⚙️ Environment Variables

### Backend (`/backend/.env`)

```env
# ─── Database ───────────────────────────────────────────
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/wallet-app

# ─── Auth ───────────────────────────────────────────────
JWT_SECRET=your_super_secret_key_here

# ─── Server ─────────────────────────────────────────────
PORT=5000
NODE_ENV=development
```

### Mobile (`/mobile/.env`)

```env
# ─── API ────────────────────────────────────────────────
API_BASE_URL=http://localhost:5000
```

---

## 🚀 Getting Started

### Prerequisites

```bash
node --version       # v18+ required
npm --version        # v9+
```

### Step 1 — Start the Backend

```bash
cd backend
npm install

# Set up environment variables
cp .env.example .env
# → Fill in MONGODB_URI and JWT_SECRET

npm start            # Starts at http://localhost:5000
```

### Step 2 — Start the Mobile App

```bash
cd mobile
npm install
npx expo start       # Starts Expo dev server
```

### Step 3 — Launch on Your Device

```
Option A: Physical Device (Easiest)
  1. Install Expo Go from App Store / Play Store
  2. Scan the QR code shown in terminal
  3. App loads instantly — no build needed!

Option B: Android Emulator
  npx expo start --android

Option C: iOS Simulator (macOS only)
  npx expo start --ios
```

---

## 🗺️ Screen Navigation Map

```
  ┌─────────────────────────────────────────────────────────┐
  │                   NavigationContainer                   │
  │                                                         │
  │   Stack.Navigator                                       │
  │   │                                                     │
  │   ├──  LoginScreen      ← Entry if not authenticated    │
  │   ├──  RegisterScreen   ← Sign up new account           │
  │   │                                                     │
  │   └──  Tab.Navigator  (after auth)                      │
  │        │                                                │
  │        ├──  🏠  HomeScreen       (Wallet Dashboard)     │
  │        ├──  📤  SendMoneyScreen  (Transfer Funds)       │
  │        ├──  📥  AddFundsScreen   (Deposit Money)        │
  │        └──  📋  HistoryScreen    (Transaction Log)      │
  │                                                         │
  └─────────────────────────────────────────────────────────┘
```

---

## 🤝 Contributing

```bash
# Fork → Clone → Branch
git checkout -b feature/your-feature

# Make changes → Commit
git commit -m "feat: add transaction search filter"

# Push → Open PR
git push origin feature/your-feature
```

**Ideas for future features:**
- 🔔 Push notifications for incoming transfers
- 📊 Spending analytics chart (monthly breakdown)
- 🌙 Dark / Light mode toggle
- 💱 Multi-currency support (₹, $, €)
- 🏷️ Transaction categories (Food, Transport, etc.)
- 🔒 Biometric lock (Face ID / Fingerprint)

---

## 👨‍💻 Author

<div align="center">

**Aarav Kumar**
*Full-Stack Mobile Developer · React Native · B.Tech CDS (2028) · Ignite Club*

[![GitHub](https://img.shields.io/badge/GitHub-aarav12e-181717?style=for-the-badge&logo=github)](https://github.com/aarav12e)

</div>

---

<div align="center">

```
  ╔═══════════════════════════════════════════════════════╗
  ║                                                       ║
  ║   BALANCE      :  ∞ ambition                          ║
  ║   TRANSACTIONS :  commits, builds, deployments        ║
  ║   STATUS       :  Active & Growing  ✅                ║
  ║                                                       ║
  ╚═══════════════════════════════════════════════════════╝
```

*Built with 💳 React Native + Expo — because your wallet should live in your pocket*

**`< / Wallet_ReactNative_App >`**

</div>
