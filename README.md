


Frontend:
⸻

🏗 Folder Structure

fedena-frontend/
├── admin-portal/
├── teacher-portal/
└── student-portal/

Each portal is a separate React app — this helps in modular deployment (micro frontends style).

You can deploy each independently (for example:
	•	admin.yourapp.com
	•	teacher.yourapp.com
	•	student.yourapp.com)

⸻

⚙ Common Setup for All Frontends

Each folder (e.g., student-portal) should be initialized like this:

npx create-react-app student-portal
cd student-portal
npm install axios react-router-dom bootstrap

Then repeat for teacher and admin.

⸻

Below, I’m giving you complete functional code for each portal.

⸻

🎓 STUDENT PORTAL

/frontend/student-portal/src/App.js

import React from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Dashboard from "./pages/Dashboard";
import Attendance from "./pages/Attendance";
import Exams from "./pages/Exams";
import Profile from "./pages/Profile";

function App() {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/attendance" element={<Attendance />} />
        <Route path="/exams" element={<Exams />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Router>
  );
}

export default App;

/frontend/student-portal/src/components/Navbar.js

import React from "react";
import { Link } from "react-router-dom";

export default function Navbar() {
  return (
    <nav className="navbar navbar-expand-lg navbar-dark bg-primary px-3">
      <Link className="navbar-brand" to="/">Fedena Student</Link>
      <div>
        <Link className="nav-link d-inline" to="/attendance">Attendance</Link>
        <Link className="nav-link d-inline" to="/exams">Exams</Link>
        <Link className="nav-link d-inline" to="/profile">Profile</Link>
      </div>
    </nav>
  );
}

/frontend/student-portal/src/pages/Dashboard.js

import React from "react";

export default function Dashboard() {
  return (
    <div className="container mt-3">
      <h2>Welcome to Student Dashboard</h2>
      <p>Access your attendance, exams, and profile information easily.</p>
    </div>
  );
}

/frontend/student-portal/src/pages/Attendance.js

import React, { useEffect, useState } from "react";
import axios from "axios";

export default function Attendance() {
  const [records, setRecords] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:8082/api/attendance")
      .then(res => setRecords(res.data))
      .catch(err => console.error(err));
  }, []);

  return (
    <div className="container mt-3">
      <h3>Attendance Records</h3>
      <ul className="list-group">
        {records.map(r => (
          <li key={r.id} className="list-group-item">
            {r.date} — {r.status}
          </li>
        ))}
      </ul>
    </div>
  );
}

/frontend/student-portal/src/pages/Exams.js

import React, { useEffect, useState } from "react";
import axios from "axios";

export default function Exams() {
  const [exams, setExams] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:8083/api/exams")
      .then(res => setExams(res.data))
      .catch(err => console.error(err));
  }, []);

  return (
    <div className="container mt-3">
      <h3>Exam Schedule</h3>
      <table className="table table-bordered">
        <thead>
          <tr><th>Subject</th><th>Date</th><th>Marks</th></tr>
        </thead>
        <tbody>
          {exams.map(e => (
            <tr key={e.id}>
              <td>{e.subject}</td>
              <td>{e.date}</td>
              <td>{e.maxMarks}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

/frontend/student-portal/src/pages/Profile.js

import React from "react";

export default function Profile() {
  const student = {
    name: "Vaishnavi Charke",
    roll: "ST12345",
    class: "10th A",
    email: "vaishnavi@student.com"
  };

  return (
    <div className="container mt-3">
      <h3>Profile Details</h3>
      <p><b>Name:</b> {student.name}</p>
      <p><b>Roll No:</b> {student.roll}</p>
      <p><b>Class:</b> {student.class}</p>
      <p><b>Email:</b> {student.email}</p>
    </div>
  );
}


⸻

👩‍🏫 TEACHER PORTAL

Repeat same setup, just different pages and API calls.

/frontend/teacher-portal/src/App.js

import React from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Dashboard from "./pages/Dashboard";
import Attendance from "./pages/Attendance";
import Exams from "./pages/Exams";

function App() {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/attendance" element={<Attendance />} />
        <Route path="/exams" element={<Exams />} />
      </Routes>
    </Router>
  );
}

export default App;

/frontend/teacher-portal/src/pages/Dashboard.js

import React from "react";

export default function Dashboard() {
  return (
    <div className="container mt-3">
      <h2>Teacher Dashboard</h2>
      <p>Manage classes, attendance, and exams here.</p>
    </div>
  );
}

/frontend/teacher-portal/src/pages/Attendance.js

import React, { useState } from "react";
import axios from "axios";

export default function Attendance() {
  const [studentName, setStudentName] = useState("");
  const [status, setStatus] = useState("");

  const markAttendance = () => {
    axios.post("http://localhost:8082/api/attendance", {
      studentName,
      date: new Date().toISOString().slice(0, 10),
      status
    }).then(() => alert("Attendance Marked"));
  };

  return (
    <div className="container mt-3">
      <h3>Mark Attendance</h3>
      <input className="form-control mb-2" placeholder="Student Name"
        value={studentName} onChange={e => setStudentName(e.target.value)} />
      <select className="form-control mb-2"
        value={status} onChange={e => setStatus(e.target.value)}>
        <option value="">Select Status</option>
        <option value="Present">Present</option>
        <option value="Absent">Absent</option>
      </select>
      <button className="btn btn-primary" onClick={markAttendance}>Submit</button>
    </div>
  );
}


⸻

🧑‍💼 ADMIN PORTAL

/frontend/admin-portal/src/App.js

import React from "react";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Navbar from "./components/Navbar";
import Dashboard from "./pages/Dashboard";
import ManageUsers from "./pages/ManageUsers";
import Reports from "./pages/Reports";

function App() {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/users" element={<ManageUsers />} />
        <Route path="/reports" element={<Reports />} />
      </Routes>
    </Router>
  );
}

export default App;

/frontend/admin-portal/src/pages/Dashboard.js

import React from "react";

export default function Dashboard() {
  return (
    <div className="container mt-3">
      <h2>Admin Dashboard</h2>
      <p>Monitor all activities across the system.</p>
    </div>
  );
}

/frontend/admin-portal/src/pages/ManageUsers.js

import React, { useEffect, useState } from "react";
import axios from "axios";

export default function ManageUsers() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:8081/api/users")
      .then(res => setUsers(res.data))
      .catch(err => console.error(err));
  }, []);

  return (
    <div className="container mt-3">
      <h3>All Users</h3>
      <ul className="list-group">
        {users.map(u => (
          <li key={u.id} className="list-group-item">
            {u.name} — {u.role}
          </li>
        ))}
      </ul>
    </div>
  );
}


⸻

🚀 Deployment Instructions (DevOps/Linux)

For each portal:

cd admin-portal
npm run build

This creates a build/ folder → deployable to:
	•	Nginx / Apache (Linux)
	•	AWS S3 + CloudFront
	•	Docker container

Example Nginx config:

sudo apt install nginx
sudo cp -r build/* /var/www/html/
sudo systemctl restart nginx


⸻
now set up DevOps deployment for Fedena School Management System frontends (React) using:

✅ Docker (to containerize apps)
✅ Nginx (to serve React build)
✅ Jenkins (for CI/CD pipeline)
✅ Linux/AWS EC2 (for hosting)

⸻

🧩 ARCHITECTURE OVERVIEW

You have 3 React frontends:

fedena-frontend/
├── admin-portal/
├── teacher-portal/
└── student-portal/

Each app will:
	1.	Be built with npm run build
	2.	Be containerized using Docker
	3.	Served using Nginx
	4.	Deployed automatically through Jenkins

⸻

🐳 STEP 1: Docker Setup for Each Portal

Inside each portal folder (admin-portal, teacher-portal, student-portal), create a file named:

Dockerfile

# Step 1: Build React app
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Step 2: Serve using Nginx
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]


⸻

.dockerignore

node_modules
build
.git


⸻

🧱 STEP 2: Build and Run Containers (manually first)

Run these commands from each folder:

# For Student portal
docker build -t fedena-student:latest .
docker run -d -p 3000:80 fedena-student

# For Teacher portal
docker build -t fedena-teacher:latest .
docker run -d -p 3001:80 fedena-teacher

# For Admin portal
docker build -t fedena-admin:latest .
docker run -d -p 3002:80 fedena-admin

✅ Access in browser:
	•	Student → http://localhost:3000
	•	Teacher → http://localhost:3001
	•	Admin → http://localhost:3002

⸻

⚙ STEP 3: Nginx Reverse Proxy (Optional, for combined entry)

You can create a central Nginx config on your Linux server to route requests:

/etc/nginx/sites-available/fedena.conf

server {
    listen 80;

    server_name yourdomain.com;

    location /student/ {
        proxy_pass http://localhost:3000/;
    }

    location /teacher/ {
        proxy_pass http://localhost:3001/;
    }

    location /admin/ {
        proxy_pass http://localhost:3002/;
    }
}

Then:

sudo ln -s /etc/nginx/sites-available/fedena.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

✅ Now you can access:
	•	yourdomain.com/student
	•	yourdomain.com/teacher
	•	yourdomain.com/admin

⸻

⚡ STEP 4: Jenkins CI/CD Setup

On your Linux Server (Ubuntu/AWS EC2)

Install Jenkins + Docker:

sudo apt update
sudo apt install openjdk-17-jdk -y
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins docker.io -y
sudo usermod -aG docker jenkins
sudo systemctl restart docker
sudo systemctl restart jenkins

Access Jenkins:
👉 http://your-server-ip:8080

⸻

Jenkins Pipeline Script (Jenkinsfile)

Create a Jenkinsfile in the root of your repo:

pipeline {
    agent any

    environment {
        IMAGE_NAME = "fedena-student"
        PORT = "3000"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/yourusername/fedena-frontend.git'
            }
        }

        stage('Build React App') {
            steps {
                dir('student-portal') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('student-portal') {
                    sh 'docker build -t $IMAGE_NAME:latest .'
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh 'docker stop $IMAGE_NAME || true'
                sh 'docker rm $IMAGE_NAME || true'
                sh 'docker run -d -p $PORT:80 --name $IMAGE_NAME $IMAGE_NAME:latest'
            }
        }
    }

    post {
        success {
            echo "✅ Deployment Successful on port $PORT!"
        }
        failure {
            echo "❌ Deployment Failed!"
        }
    }
}

💡 You can duplicate this pipeline for teacher and admin frontends — just change IMAGE_NAME and PORT.

⸻

☁ STEP 5: Deployment on AWS

You can deploy this setup on:
	•	AWS EC2 Ubuntu (cheapest & simplest)
	•	AWS ECS / EKS (for scaling later)
	•	AWS S3 + CloudFront (for static hosting if you don’t want Docker)

⸻

🧪 STEP 6: Verify

Run:

docker ps

You should see:

CONTAINER ID   IMAGE               PORTS
abc123         fedena-student      0.0.0.0:3000->80/tcp
def456         fedena-teacher      0.0.0.0:3001->80/tcp
ghi789         fedena-admin        0.0.0.0:3002->80/tcp

Access in your browser:

http://<server-ip>:3000
http://<server-ip>:3001
http://<server-ip>:3002

All React frontends should load correctly.

⸻