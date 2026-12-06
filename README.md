<h1 align="center">Hi, I'm Samin 👋</h1>
<h3 align="center">Forward Deployed Engineer · I sit with the customer, then ship what they need</h3>

<p align="center">
I work on-site with real businesses in Bangladesh, find where the work actually breaks,<br/>
and ship production software around it: ERPs, AI pipelines, computer vision and hardware integrations.
</p>

---

### 🚀 Featured work

#### 🏗️ [Sand-Trading & Dredging ERP](https://github.com/samin2005/sand-trading-erp-showcase) — built on-site for a 3-company group
Bilingual (বাংলা / English) ERP and POS for a dredging and sand-trading group. Requirements were gathered in the yard, not from a spec.
- **Hardware in a web app:** USB fingerprint reader via a local Node bridge (FFI → vendor SDK). One touch fills a driver's challan
- **AI that fills forms but never saves them:** Bangla voice entry and an in-app assistant, with every action validated on the server
- **One app, separate schema per company**, head-office oversight, WebAuthn approvals, QR and face attendance, HR, chat, SMS and WhatsApp
- **Runs on one office PC:** one-click `start.bat` deploy, Cloudflare Tunnel on the client's domain, host lock, daily backups
- `Next.js 15` `TypeScript` `Prisma` `PostgreSQL (Neon)` `WebAuthn` `Gemini` `Cloudflare`

#### 🎯 [Lead Collector](https://github.com/samin2005/lead-collector) — AI lead detection for Facebook sellers
Detects buying intent in **Bangla and Banglish** Facebook Page comments and gets the seller
to the buyer first: instant alert, guarded AI auto-reply, lead pipeline. Running in production.
- **Cost-aware layered classifier:** noise filter → keyword matcher → LLM only as a last resort
- **Safe public AI replies:** the model never sees prices; its output is checked before posting
- **Provider-agnostic LLM layer:** Gemini and Claude behind one interface
- `Next.js` `TypeScript` `Supabase` `Facebook Graph API` `Gemini` `Claude` `Vercel`

#### 🎥 [Factory Face Recognition](https://github.com/samin2005/factory-face-recognition) — CCTV attendance for ~19,000 employees
Real-time face recognition on existing factory CCTV, writing attendance straight to the ERP.
- YOLOv8-face → ByteTrack → quality gate → ArcFace embeddings → FAISS matching
- **Temporal voting** recognises people whose individual crops are all too poor to match
- Disk-backed queue handles **200–280 people at shift change** without dropping a face
- `Python` `FastAPI` `InsightFace` `FAISS` `OpenCV` `React` `Oracle` `Docker`

#### 📦 [Reels Uploader](https://github.com/samin2005/reels-uploader-showcase) — multi-platform video automation, sold under license
A Windows tool that publishes Reels and Shorts on its own to Facebook, YouTube, Instagram, TikTok and X
through Playwright browser automation, controlled from a local web panel.
- **Hands-off pipeline:** folder watch, scheduled batches per Page, download from a link (yt-dlp) → cut into clips (ffmpeg) → upload
- **Multi-account:** a separate browser profile per Facebook account, automatic Page creation, uploads limited to chosen countries
- **Licensing I built:** Ed25519-signed per-PC keys, an online activation server on Cloudflare Workers + D1 with device limits, revocation and a multi-admin dashboard
- **Code protection:** obfuscation + V8 bytecode, signed auto-updates checked with SHA-256
- `Node.js` `Playwright` `ffmpeg` `yt-dlp` `Cloudflare Workers` `D1` `Ed25519`

---

### 🧰 Tech stack

**AI / ML**<br/>
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![PyTorch](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white)

**Languages & frameworks**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)

**Data, infra & integrations**<br/>
![PostgreSQL](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Meta](https://img.shields.io/badge/Facebook_Graph_API-0866FF?style=flat-square&logo=meta&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-555555?style=flat-square&logo=webhooks&logoColor=white)

---

### 💡 How I work
- **Start where the work happens.** I learn the problem in the yard, on the factory floor or in the office, then turn it into software.
- **Production first.** Each featured project above runs for a real business, not just as a demo.
- **Deploy where the customer is.** That can be a single office PC, existing CCTV or a USB sensor. I make it run there, reliably.
- **Cost is a design constraint.** Cheap deterministic layers handle the bulk of the work, and the LLM only gets what they can't resolve.
- **AI output gets checked before it acts.** Models are guarded and their output is validated before it reaches customers.
- **I write down what broke.** Incidents become design rules and documentation.

---

<p align="center"><i>Open to Forward Deployed Engineer and AI Automation Engineer roles · Remote or Bangladesh</i></p>
