# 🏙 ResolveOne – Frontend

ResolveOne is a **dual-impact platform** designed to empower citizens and individuals by providing easy systems for reporting and resolving **civic issues** (like potholes, streetlights, garbage) and sharing **personal struggles** anonymously for timely support.  
This repository contains the **frontend codebase** built using **React.js / React Native**.

---

## 🚀 Features

### Civic Issue Reporting
- 📍 Report civic problems with **photo, GPS auto-tagging, and description**
- 🗺 Interactive **live map** showing reported issues
- 🔔 Track complaint progress with **real-time updates and notifications**
- 🏢 Reports automatically routed to **relevant departments**

### Mental Health Support
- 🔒 Share problems **anonymously** without fear of judgment
- 🤖 AI/NLP detects **threat level** in posts
- 👥 Community reactions & support system
- 📬 Direct follow-up from support team in serious cases

### Shared Features
- Responsive, **mobile-first UI**
- Simple and intuitive navigation
- Integration-ready with backend APIs
- Scalable architecture for future modules

---

## 🛠 Tech Stack

- **React.js / React Native** – Frontend framework
- **Redux Toolkit / Context API** – State management
- **Axios / Fetch API** – API communication
- **React Router DOM** – Routing
- **TailwindCSS / Material UI** – Styling
- **Map APIs (Google Maps/Leaflet)** – Civic issue mapping
- **Firebase** – Notifications & optional auth

---

## 📂 Project Structure

```

resolveone-frontend/
│── public/              # Static assets
│── src/
│   │── assets/          # Images, icons
│   │── components/      # Reusable UI components
│   │── pages/           # Page-level components
│   │── hooks/           # Custom hooks
│   │── services/        # API services
│   │── store/           # Redux/Context store
│   │── utils/           # Helper functions
│   │── App.js           # Root app component
│   │── index.js         # Entry point
│── package.json         # Dependencies & scripts

````

---

## ⚡ Installation & Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-username/resolveone-frontend.git
   cd resolveone-frontend
````

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start development server**

   ```bash
   npm start
   ```

4. **Build for production**

   ```bash
   npm run build
   ```

---

## 🔗 API Integration

* The frontend communicates with the **ResolveOne Backend API**.
* Configure API base URL in `.env` file:

```
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🤝 Team Members

* **Aman Prajapati (Leader)** – Coding, Producing, Pitch
* **Deepanshu** – Coding & Development
* **Harshit** – Testing & QA
* **Abhi Kumar** – Testing & QA
* **Dhruv Sangwan** – Project Management
* **Nancy** – Pitch & Communication

---

## 📜 License

This project is licensed under the **MIT License** – free to use, modify, and distribute.

---

## 🌟 Acknowledgments

* Built as part of a **Hackathon Project**
* Focused on **civic engagement and mental well-being**
* Empowering communities by ensuring **every problem is heard and resolved**
