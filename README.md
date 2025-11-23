# 🔗 TinyLink — URL Shortener  
A modern, full-stack URL Shortening application built with **React**, **Node.js**, and **MongoDB**.  
TinyLink allows users to generate short URLs, view analytics, and manage links with a clean dashboard UI.

---

## 🚀 Features

### ✔ Core Functionality  
- Shorten long URLs instantly  
- Custom short code support (6–8 characters)  
- Redirect using short URLs  
- Track total clicks  
- Track last clicked date  
- List all short URLs  
- View detailed stats  
- Delete short URLs

### ✔ Smart Validations  
- Invalid URL detection  
- Prevent duplicate short codes  
- 404 when visiting deleted/invalid short URLs

### ✔ UI Features  
- Clean and responsive dashboard  
- Table view: Short URL | Long URL | Clicks | Last Clicked | Actions  
- Instant updates without refresh

---

## 🧱 Tech Stack

### **Frontend**
- React (Vite)
- CSS (Custom styling)
- Fetch API

### **Backend**
- Node.js  
- Express.js  
- MongoDB + Mongoose  
- dotenv  
- CORS  

### **Database**
- MongoDB Atlas (Cloud)

---

## 🏗️ Project Architecture

URLShorten/
│
├── backend/
│ ├── server.js
│ ├── models/
│ │ └── Url.js
│ ├── .env
│ ├── .env.example
│ └── package.json
│
└── frontend/
└── my-url/
├── src/
│ ├── pages/
│ │ └── Dashboard.jsx
│ ├── components/
│ │ ├── CreateForm.jsx
│ │ ├── LinkTable.jsx
│ │ └── Stats.jsx
│ ├── services/
│ │ └── api.js
│ ├── App.jsx
│ ├── main.jsx
│ └── index.css
├── vite.config.js
└── package.json

---

## 🌐 Live Demo (Optional for Interview)
> 📌 Add these once deployed  
- **Frontend URL:** https://your-frontend.vercel.app  
- **Backend URL:** https://your-backend.onrender.com  
- **Demo Video:** (Upload YouTube link)  
- **ChatGPT Transcript:** (Paste link)

---

## 📡 API Endpoints

### ➤ **Health Check**
`GET /healthz`  
→ `{ ok: true, version: "1.0" }`

---

### ➤ **Create Short URL**
`POST /api/links`

#### Request:
```json
{
  "url": "https://example.com/very/long/url",
  "code": "abc123"
}
{
  "shortUrl": "http://localhost:5000/abc123",
  "shortCode": "abc123",
  "longUrl": "https://example.com/very/long/url"
}
➤ Get All Links

GET /api/links

➤ Get Link Stats

GET /api/links/:code

➤ Delete Short URL

DELETE /api/links/:code

➤ Redirect

GET /:code → redirects to actual long URL

⚙️ Installation & Setup
🔹 1. Clone the Repository
git clone https://github.com/<username>/<repo-name>.git
cd URLShorten

🖥️ Backend Setup (Node + Express)
🔹 2. Navigate to backend
cd backend
npm install

🔹 3. Create .env
PORT=5000
BASE_URL=http://localhost:5000
MONGO_URL=your-mongodb-connection-string

🔹 4. Start Server
node server.js

💻 Frontend Setup (React + Vite)
🔹 5. Navigate to frontend
cd frontend/my-url
npm install

🔹 6. Start App
npm run dev


Visit:
👉 http://localhost:5173

🧪 How to Use

Open the dashboard

Enter a long URL

(Optional) Enter a custom short code

Click Create Short URL

View URL list immediately in the table

Click “View Stats” to see analytics

Click “Delete” to remove a link

Try opening the short URL in browser

☁️ Deployment (Optional)
Backend (Node)

Render.com

Railway.app

Cyclic.sh

AWS EC2

Frontend (React)

Vercel

Netlify

🧾 ChatGPT Assistance

As required by the assignment:
This project was developed with help from ChatGPT.
Include the transcript link here once you generate it.


⭐ If you like this project, give it a star on GitHub!

---

If you want, I can generate:

✔ A **logo** for TinyLink  
✔ A **banner image** for the README  
✔ A **GIF preview** of the project  
✔ A **fancy color theme** README  
✔ A **GitHub badges version**

Just tell me — I’ll make it perfect!
