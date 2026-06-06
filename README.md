# 🏭 Godown Dispatch Management Portal

> **Cloud-based Warehouse Operations Web App** — Built for Ultrapolis Lifescience Pvt. Ltd.

![Status](https://img.shields.io/badge/Status-Live-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Google%20Apps%20Script-blue)
![Type](https://img.shields.io/badge/Type-Web%20App-orange)
![Made by](https://img.shields.io/badge/Made%20by-Vikas%20Sharma-purple)

---

## 📌 Overview

A fully automated, cloud-based warehouse operations portal that digitizes the entire daily workflow of warehouse staff — eliminating paperwork and ensuring orders dispatch without delays.

Built entirely on **Google Workspace ecosystem** with real-time sync to a Google Sheets tracking database.

---

## 🔄 5-Stage Dispatch Pipeline

```
📦 Picker  →  🔍 Auditor  →  📦 Packing  →  🚚 TSS  →  ✅ Dispatch
```

Each order automatically moves through stages. Workers can only access their assigned stage via PIN login.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 **PIN-Based Auth** | Role-specific PIN login — each worker accesses only their stage |
| 📺 **Live TV Mode** | High-resolution real-time dashboard for floor managers |
| ⏱️ **SLA Tracking** | Auto-calculates planned vs actual time — alerts on breach |
| ↩️ **Rework Logging** | Wrong items trigger automatic rework log + picker accuracy tracking |
| 📊 **KPI Dashboard** | Real-time performance metrics for all workers |
| 📥 **CSV Export** | Custom date-range filters for worker efficiency reports |
| 🔒 **ScriptLock** | Concurrency control — prevents data crash when 2 workers update simultaneously |
| 🔄 **Auto-Polling** | Live updates without page reload |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript (ES6) |
| **Backend** | Google Apps Script (V8 Engine) |
| **Database** | Google Sheets API (relational ledger) |
| **Auth** | Custom PIN-based authentication |
| **Concurrency** | ScriptLock Service |
| **Deployment** | Google Apps Script Web App |

---

## 📈 Business Impact

- ✅ **Zero Manual Errors** — Automated validation eliminates packing mistakes
- ✅ **100% Accountability** — Exact time tracking per worker per challan
- ✅ **Real-Time Transparency** — TV Mode shows live floor status to entire team
- ✅ **Paperwork Eliminated** — Full digital workflow, zero physical registers

---

## 👨‍💻 Developer

**Vikas Sharma** — MIS Executive & Data Automation Specialist

- 🌐 Portfolio: [17vikasprofile.netlify.app](https://17vikasprofile.netlify.app)
- 💼 LinkedIn: [linkedin.com/in/vikas-sharma-84a157197](https://linkedin.com/in/vikas-sharma-84a157197)
- 📧 Email: 17vikas2001@gmail.com

---

> *This repository contains project documentation only. Source code is proprietary.*
