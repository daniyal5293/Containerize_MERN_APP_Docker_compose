---

# 3 TIER: MERN Stack Application (Dockerized with Docker Compose)

This project is a **fully Dockerized MERN Stack application** (MongoDB, Express, React (Vite), Node.js).
It can be run **manually using Docker** or **easily using Docker Compose with a single command**.

---

## 📦 Tech Stack

* **Frontend**: React (Vite)
* **Backend**: Node.js + Express
* **Database**: MongoDB
* **Containerization**: Docker & Docker Compose

---

## 🧑‍💻 Prerequisites

Before starting, make sure you have the following installed:

### 1️⃣ Docker Desktop

Download and install Docker Desktop from:

```
https://www.docker.com/products/docker-desktop/
```

After installation:

* Make sure Docker Desktop is **running**
* Verify installation:

```bash
docker --version
docker compose version
```

---

## 📥 Clone the Repository

Clone this project from GitHub:

```bash
git clone https://github.com/daniyal5293/Containerize_MERN_APP_Docker_compose.git
cd Containerize_MERN_APP_Docker_compose
```

---

## 🐳 Docker Setup Options

You can run this project in **two different ways**:

---

## 🔹 Option 1: Manual Docker Process (Learning Purpose)

This approach helps you understand how Docker works step-by-step.

### Steps:

1. create network for security
2. Build frontend and backend images
3. Run mongoDB container
4. Create and connect containers using a network


Example (simplified):
we already have dockerfiles for frontend and backend so just execute below commands one by one
```bash
docker network create mern-demo
cd mern/frontend
docker build -t mern-frontend .
docker run --name=frontend --network=mern-demo -d -p 5173:5173 mern-frontend
docker run --network=mern-demo --name mongodb -d -p 27017:27017 -v “C:\Users\Your-Name\opt\data:/data/db” mongo:latest
docker build -t mern-backend .
docker run --name=backend --network=mern-demo -d -p 5050:5050 mern-backend
```

⚠️ This method is **time-consuming** and **not recommended** for production.

---

## 🔹 Option 2: Docker Compose (Recommended)

This project already includes a **`docker-compose.yaml`** file in the root directory.

Docker Compose:

* Builds images
* Creates containers
* Sets up networking
* Starts everything together

### ▶️ Run the Entire App with ONE Command

From the project root:
First thing First: change this "192.168.1.6" with your IPv4 see below commands to find it
```bash
ipconfig //windows
ip a //linux
```
```bash
docker compose up
```

Or in detached mode (preferred):

```bash
docker compose up -d
```

That’s it 
Your containers will be created automatically.

---

## 🌐 Access the Application (Local)

Once Docker Compose is running:

| Service     | URL                       |
| ----------- | ------------------------- |
| Frontend    | `http://localhost:5173`   |
| Backend API | `http://localhost:5050`   |
| MongoDB     | Internal (Docker network) |

---

## 📡 Access the App on Another Laptop (LAN Only)

I successfully accessed this application on **another laptop on the same Wi-Fi network (LAN)**.

### 🔹 Step 1: Allow Ports in Windows Firewall

On the host machine (where Docker is running):

1. Open **Windows Defender Firewall**
2. Go to **Advanced Settings**
3. Add **Inbound Rules**
4. Allow TCP ports:

   * `5173` (Frontend)
   * `5050` (Backend)

---

### 🔹 Step 2: Fix Frontend API Calls (IMPORTANT)

By default, frontend API calls often look like this:

```js
fetch("http://localhost:5050/record")
```

⚠️ This will **NOT work** on another laptop.

You must replace `localhost` with the **host machine’s LAN IP address**.

Example:

```js
fetch("http://your_public_ipv4:5050/record")
```

📌 Update this in **two frontend files e.g Record.jsx RecordList.jsx** where API calls are made. 

---

### 🔹 Step 3: Access from Another Laptop

On another laptop connected to the **same Wi-Fi (LAN)**:

```text
http://your_public_ipv4:5173
```

---

## Important Notes

* This setup works on **LAN only**, not VLAN
* MongoDB is **not exposed publicly**
* This setup is for **learning & development**
* For public access, use:

  * ngrok
  * Cloudflare Tunnel
  * Cloud VPS (AWS / DigitalOcean)

---


##  Final Command (TL;DR)

After cloning the repo:

```bash
docker compose up
```

Open:

```
http://localhost:5173
```
---

## Conclusion

This project demonstrates:

* Full MERN stack containerization
* Docker vs Docker Compose
* LAN-based access across devices
* Real-world networking considerations

Feel free to clone, run, and experiment 

---
