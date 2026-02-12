
<img width="1920" height="869" alt="image" src="https://github.com/user-attachments/assets/c7ecaafb-be96-4a62-9537-441ef3464a08" />

---

Here’s a clean GitHub README.md for your React + Firebase Realtime Database User Manager CRUD project.
Just copy-paste into README.md in your repo.

Writing
🔥 React Firebase User Manager (CRUD)

A simple User Manager Web App built with React + Firebase Realtime Database that allows you to:

➕ Add users

📖 Read users

✏️ Edit users

❌ Delete users

🔍 Search users

🟢 Live Firebase connection

Perfect for learning Firebase CRUD operations in React.

📸 Preview

User Manager UI with add, edit, delete and search functionality.

🚀 Tech Stack

React (Vite)

Firebase Realtime Database

Bootstrap / React-Bootstrap

Redux Toolkit (if used)

JavaScript (ES6)

📂 Project Structure
src/
 ┣ components/
 ┃ ┣ EditRow.jsx
 ┃ ┗ Toast.jsx
 ┣ firebase/
 ┃ ┗ config.js
 ┣ store/
 ┃ ┗ store.js
 ┣ features/
 ┃ ┗ userSlice.js
 ┣ App.jsx
 ┗ main.jsx
🔧 Installation
git clone https://github.com/your-username/firebase-user-manager.git
cd firebase-user-manager
npm install
npm run dev
🔥 Firebase Setup
1. Create Firebase project

Go to 👉 https://console.firebase.google.com

2. Enable Realtime Database

Create database

Start in test mode

Copy database URL

3. Add config

Create file:

src/firebase/config.js
import { initializeApp } from "firebase/app";
import { getDatabase } from "firebase/database";

const firebaseConfig = {
  apiKey: "YOUR_KEY",
  authDomain: "YOUR_DOMAIN",
  databaseURL: "YOUR_DB_URL",
  projectId: "YOUR_ID",
  storageBucket: "YOUR_BUCKET",
  messagingSenderId: "YOUR_MSG",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
export const db = getDatabase(app);
🧠 Features

Add user with name & email

Edit existing user

Delete user

Live Firebase sync

Search filter

Toast messages

Responsive UI

📦 Build for Production
npm run build
⚠️ Common Errors
Firebase URL error

Make sure:

databaseURL: "https://YOUR-PROJECT-ID-default-rtdb.firebaseio.com/"
Node version warning

Update Node:

node -v

Use Node 20+

📸 Screenshots

Add screenshots here later.

🤝 Contributing

Pull requests are welcome.
For major changes, open an issue first.

👨‍💻 Author

Krushnal Bhatti

⭐ Support

If you like this project, give it a star ⭐ on GitHub.


