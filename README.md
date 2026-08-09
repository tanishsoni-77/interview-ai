# 🎯 Interview AI

A Full Stack GenAI-powered Job Interview Preparation Platform that analyzes your resume against a job description and generates a personalized interview strategy — technical questions, behavioral questions, skill gap analysis, and an ATS-optimized resume.

🔗 **Live Demo:** [interview-ai-rho-rose.vercel.app](https://interview-ai-rho-rose.vercel.app)

---

## ✨ Features

- 🔐 **JWT Authentication** — secure login/register with token blacklisting on logout
- 📄 **Resume Upload & Parsing** — extract and analyze resume content automatically
- 🎯 **AI-Powered Skill Gap Analysis** — compares your profile against the job description
- 💬 **Personalized Interview Questions** — technical, behavioral, and resume-based questions with model answers
- 🗺️ **Interview Roadmap** — a tailored preparation plan based on skill gaps
- 📑 **ATS-Optimized Resume Generation** — get a resume tailored to pass ATS filters
- 🖨️ **PDF Report Generation** — download your interview prep report and resume as PDF

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React.js, React Router, Axios, SCSS |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose) |
| **AI** | Google Gemini API |
| **Auth** | JWT, bcrypt |
| **PDF Generation** | Puppeteer |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## ⚙️ How It Works

1. User uploads their resume and pastes a target job description
2. The React frontend sends this data to the Node.js/Express backend via Axios
3. The backend forwards the data to the **Google Gemini API**
4. Gemini compares the resume against the job description, identifies skill gaps, and generates a personalized interview strategy
5. The report is stored in **MongoDB** and made accessible to the authenticated user via **JWT**
6. Users can download an **ATS-friendly resume** and full report as a **PDF**, generated using Puppeteer

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB Atlas account
- Google Gemini API key

### Installation

```bash
# Clone the repository
git clone https://github.com/tanishsoni-77/interview-ai.git
cd interview-ai

# Backend setup
cd Backend
npm install
npm run dev

# Frontend setup (in a new terminal)
cd Frontend
npm install
npm run dev
```

### Environment Variables

Create a `.env` file in both `Backend/` and `Frontend/` directories:

**Backend `.env`**
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key

**Frontend `.env`**
VITE_API_URL=your_backend_url

---

## 📌 Project Highlights

- Resolved production deployment challenges including Puppeteer/Chrome configuration on Render, SPA routing on Vercel, and environment-based API configuration
- Implemented secure authentication with httpOnly cookies and server-side token blacklisting on logout
- Designed a clean, dark-themed UI focused on readability and user experience

---

## 👤 Author

**Tanish Soni**  
[GitHub](https://github.com/tanishsoni-77)