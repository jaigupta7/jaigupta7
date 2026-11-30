<h1 align="center">Hi, I'm Jai Gupta 👋</h1>
<h3 align="center">System Integration · AI/ML · Networking · Cloud · Data · Security</h3>

<p align="center">
  <a href="https://linkedin.com/in/jai-gupta"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-two-blond-86.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://live.wayda.club"><img src="https://img.shields.io/badge/WAYDA-live-22c55e?style=for-the-badge" alt="WAYDA live"/></a>
</p>

- 🎓 B.Tech Computer Science (AI & ML), Manav Rachna University, 2023–2027
- 🔧 I connect AI models, APIs, real-time networking and cloud infrastructure into products people use
- 🚀 Currently building **WAYDA** (live AI coaching) and shipping client platforms end to end
- 🇯🇵 Learning Japanese (JLPT N5/N4 target) for a long-term career in Japan

---

## 🚀 Production work

### 🧘 WAYDA: real-time AI coaching platform · [live.wayda.club](https://live.wayda.club)
Live group sessions where a coach sees every participant's posture in real time.
- **AI:** MediaPipe Pose in the browser; joint angles (elbows, knees, hips, shoulders) computed with vector geometry
- **Networking:** WebRTC video on LiveKit (SFU) + Socket.IO for pose data, chat, raise-hand and mic state
- **Backend:** Express + TypeScript + MongoDB, JWT auth, Helmet, rate limiting, scheduled WhatsApp reminders
- **Infra:** AWS EC2 (Linux), Nginx reverse proxy, HTTPS/TLS, PM2 · installable PWA (Serwist)

### 📣 Inable: brand × creator campaign platform · [inable.in](https://inable.in)
- 3 roles (brand, creator, admin) with a full campaign workflow: allocate → proof → verify → pay
- Express + TypeScript REST API, MongoDB, JWT in HTTP-only cookies, RBAC, OTP + Google sign-in, Resend email
- Next.js frontend on Vercel; backend on AWS EC2 with PM2 and a one-step Bash deploy script that verifies the live commit

### 🏢 StackX: venture-studio platform · [stackxventure.com](https://www.stackxventure.com)
- Founder applications (5-step form + video pitch), live "journey" feed, admin dashboard
- Next.js + Supabase (Postgres, Auth, Storage) with Row Level Security

### ✅ Steady: private habit tracker PWA
- Streaks, history and groups with database-enforced rules (Supabase RLS); installable PWA

> Source for these is private (client and production code). Happy to walk through it in an interview.

---

## 🧠 AI / ML projects (public)

| Project | What it does | Stack |
|---|---|---|
| [**Swasthya Alert**](https://github.com/jaigupta7/water-outbreak-app-final-) | Predicts water-borne disease outbreak risk from 22 water-quality, health and socio-economic inputs | Random Forest · scikit-learn · Streamlit |
| [**Water Outbreak LSTM**](https://github.com/jaigupta7/water-outbreak-app) | Stacked LSTM (64→32) time-series model for typhoid outbreak risk | TensorFlow / Keras · Streamlit |
| [**Breast Cancer Detection**](https://github.com/jaigupta7/FINAL-breast-cancer-project) | Benign vs malignant classifier on the Wisconsin Diagnostic dataset (30 features) | Logistic Regression · scikit-learn · Streamlit |
| [**Conversational Image Recognition**](https://github.com/jaigupta7/ITR) | Research project: CNN image recognition + chat-style Q&A (fruit use case) | CNN · TensorFlow · OpenCV |
| [**Wayda Wellness Report Builder**](https://github.com/jaigupta7/wayda-wellness) | Extracts data from 5 PDFs (text + OCR), applies a rules engine, generates the final PDF report | Python · Tesseract OCR · SQLite · Streamlit |
| [**Harbor RL canary**](https://github.com/jaigupta7/harbor-rl-canary-jaigupta7) | Designed and calibrated an RL bug-fixing task for AI coding agents, with ablation runs and reward analysis | Python · Harbor · LLM agents |

---

## 🛠 Tech stack

**AI / ML**
<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
</p>

**Backend & integration**
<p>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
<img src="https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white"/>
<img src="https://img.shields.io/badge/REST_APIs-0052CC?style=flat-square"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
</p>

**Frontend**
<p>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white"/>
</p>

**Data, cloud & security**
<p>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/TLS%2FSSL-2C3E50?style=flat-square&logo=letsencrypt&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
</p>

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=jaigupta7&show_icons=true&count_private=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jaigupta7&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=jaigupta7&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

---

## 🏆 Highlights
- 🥈 **NASA Space Apps 2025:** 1st Runner-Up
- 📜 **Patent (accepted):** Smart Predictive Hazard Helmet
- 📝 **2 ML research papers accepted** (CNN, deep learning)
- 💼 Software Developer Intern, **Inable Marketing Solutions** (systems & integration) and **Supply Note** (GA4/GTM analytics integration)
