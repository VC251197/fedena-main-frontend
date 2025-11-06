🎓 Fedena School Management System — Frontend

📘 Overview

This is the frontend application for the Fedena School Management System.
The system provides a responsive and user-friendly interface for managing school operations such as student data, attendance, exams, fees, and administration.

The frontend communicates with the backend through RESTful APIs, ensuring seamless data flow between modules for Admin, Teacher, Student, and Parent roles.

⸻

🏗 Tech Stack

Component	Technology
Frontend Framework	React.js (with Vite or Create React App)
Styling	Tailwind CSS / Bootstrap / CSS3
State Management	React Hooks / Context API
Routing	React Router DOM
API Communication	Axios / Fetch API
Deployment	Netlify / Vercel / AWS S3 / GitHub Pages
Version Control	Git & GitHub


⸻

⚙ Features
	•	🔐 User Authentication (Admin, Teacher, Student, Parent)
	•	🧑‍🎓 Student Information Management
	•	🧾 Fee & Payment Records
	•	📈 Attendance & Performance Tracking
	•	🧑‍🏫 Teacher & Class Management
	•	🗓 Exam Timetable & Results Display
	•	🎨 Responsive and clean UI
	•	🌐 Integration with RESTful Backend APIs

⸻

🚀 Getting Started

1️⃣ Clone the Repository

git clone https://github.com/yourusername/fedena-frontend.git
cd fedena-frontend


⸻

2️⃣ Install Dependencies

npm install


⸻

3️⃣ Configure Environment Variables

Create a .env file in the project root directory and add:

REACT_APP_API_BASE_URL=http://localhost:5000

📝 Replace http://localhost:5000 with your actual backend server URL (e.g., deployed AWS EC2 URL).

⸻

4️⃣ Run in Development Mode

npm start

or (if using Vite):

npm run dev

Now visit:
👉 http://localhost:3000 (default port)
or the port shown in your terminal.

⸻

🧩 Folder Structure

fedena-frontend/
│
├── public/                # Static assets
├── src/
│   ├── components/        # Reusable UI components (Navbar, Sidebar, etc.)
│   ├── pages/             # Page views (Login, Dashboard, Students, etc.)
│   ├── routes/            # Route configurations
│   ├── services/          # API integrations using Axios
│   ├── context/           # Global state management (optional)
│   ├── assets/            # Images and icons
│   ├── App.js             # Main component
│   └── main.jsx / index.js  # App entry point
│
├── .env                   # Environment variables
├── package.json
└── README.md


⸻

🧪 Build for Production

To generate an optimized production build:

npm run build

This creates a /build (or /dist if using Vite) folder containing static production files.

⸻

☁ Deployment Guide

You can deploy your frontend easily on Netlify, Vercel, or GitHub Pages.

⸻

🔹 Option 1 — Deploy on Netlify
	1.	Push your code to GitHub.
	2.	Go to https://app.netlify.com￼.
	3.	Click New Site from Git → Connect your GitHub repo.
	4.	Set build command:

npm run build

and publish directory:

build

(or dist if you’re using Vite)

	5.	Click Deploy Site.

Netlify will build and host your site automatically.
✅ Example: https://fedena-school.netlify.app

⸻

🔹 Option 2 — Deploy on Vercel
	1.	Push your repo to GitHub.
	2.	Visit https://vercel.com￼.
	3.	Click Add New Project → Import your GitHub repo.
	4.	Vercel auto-detects React; just click Deploy.

✅ Example: https://fedena-frontend.vercel.app

⸻

🔹 Option 3 — Deploy on GitHub Pages

If using Create React App:

npm install gh-pages --save-dev

Add to package.json:

"homepage": "https://yourusername.github.io/fedena-frontend",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}

Then run:

npm run deploy


⸻

🔗 Backend Integration

The frontend connects to your backend APIs using the REACT_APP_API_BASE_URL defined in .env.

Example (in your services/api.js file):

import axios from "axios";

const api = axios.create({
  baseURL: process.env.REACT_APP_API_BASE_URL,
});

export default api;

Example API calls:

// Login API
await api.post('/auth/login', { email, password });

// Get Students
await api.get('/students');

// Add Student
await api.post('/students', formData);


⸻

🧠 Troubleshooting

Problem	Cause	Solution
API not connecting	Wrong backend URL	Check .env and backend port
Build failing	Missing dependencies	Run npm install
Blank page on deploy	Wrong homepage path or router setup	Use BrowserRouter with proper base URL
Environment variable not loading	Missing REACT_APP_ prefix	Prefix all env variables with REACT_APP_


⸻

💡 Future Enhancements
	•	Add dark/light mode toggle
	•	Implement admin analytics dashboard
	•	Enable role-based routing protection
	•	Add notifications and announcements module
	•	Integrate CI/CD pipeline for auto-deploys