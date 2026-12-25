<h1 align="center">AI Supplier Registration</h1>
<p align="center"><b>Suppliers upload their documents. AI fills in the form. People approve. Built on Oracle APEX.</b></p>

<p align="center"><img src="assets/60-days-to-6-minutes.jpg" alt="Supplier registration: from 60 days to 6 minutes" width="900" /></p>

<p align="center">
  <img src="https://img.shields.io/badge/Oracle%20APEX-26.2-F80000?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/Oracle%20Database-C74634?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure%20OpenAI-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Oracle%20Fusion-ERP-16233D?style=for-the-badge" />
</p>

<p align="center"><a href="assets/video/supplier-registration-demo.mp4"><b>🎬 Watch the full video</b></a> &nbsp;·&nbsp; about 90 seconds, no sound · highlights below</p>

<p align="center"><img src="assets/video/supplier-registration-demo.gif" alt="AI Supplier Registration demo" width="900" /></p>

> This repository is a **showcase**: overview, screenshots and video. The application source code is not published.
>
> The pictures and the video are **demo screens**, redrawn to illustrate the workflow. Every company, person, number and document in them is made up.

---

## 🚀 The result: from 60 days to 6 minutes

| | Before | Now |
|---|---|---|
| **Supplier registration** | **60 days** | **6 minutes** |
| **Filling in the form** | Typed by hand | Pre-filled by AI, checked by the supplier |
| **Checking documents** | Manual, after submission | Automatic, during upload |
| **Finding differences** | Field by field | Listed for the reviewer |

---

## 📌 Why this app

Registering a supplier usually means long forms and a lot of checking. The supplier types details that are already printed on a license, a tax certificate and a bank letter. A reviewer then compares each value with the documents by hand.

**AI Supplier Registration** reads the documents first. It fills in the form, checks the documents while the supplier is still there, and gives the reviewer a clear list of differences. The decision always stays with a person.

---

## 🧩 Three connected apps

| App | For | What it does |
|---|---|---|
| **1. Supplier Registration** | New suppliers | Upload documents, check the details AI filled in, choose work categories, submit |
| **2. Supplier Pre-Qualification** | Suppliers already in the ERP | Request new work categories without registering again |
| **3. Control Center** | Business users | See every registration, review the AI findings, approve or reject |

---

## ⚙️ How it works

```mermaid
flowchart LR
    A["🏢 New supplier"] --> B["📝 Supplier<br/>Registration"]
    C["🔁 Existing supplier"] --> D["📋 Pre-Qualification"]
    B --> E["📎 Document checks<br/>n8n workflows"]
    D --> E
    E --> F["🤖 AI reads the documents<br/>and suggests categories"]
    F --> G["✍️ Supplier checks<br/>and submits"]
    G --> H["🔍 AI compares the form<br/>with the documents"]
    H --> I["🧑‍💼 Control Center<br/>review"]
    I -->|"approved"| J["🏢 Oracle Fusion"]
    I -->|"rejected"| K["✋ Closed with a reason"]
```

1. **The supplier signs in** with a one-time e-mail code. Existing suppliers use single sign-on.
2. **Documents are checked on upload**: right type, readable and in date.
3. **AI fills in the form** from the license, tax certificate, bank letter and business card.
4. **AI suggests work categories** that fit the licensed activities, and reads the experience references.
5. **The supplier checks everything** and submits.
6. **A second AI review** compares the form with the documents and gives a data quality score.
7. **A reviewer decides** in the Control Center.

---

## ✨ Features

### 📎 Upload once
- Reads trade licenses, tax certificates, bank letters, business cards and company profiles
- Refuses a wrong, expired or unsupported document straight away and says why
- Every value filled in by AI is marked and can be corrected

### 🏦 Bank letter checks
- Tells a letter issued by a bank from one written by the supplier
- Sends unclear letters to manual review
- Checks the IBAN against the rules of its country

### 🎯 Work categories and references
- Compares licensed activities with the full category list and suggests the closest matches
- Reads client, title, value and dates from contracts, award letters and completion certificates
- Points to the exact detail that needs fixing

### 🔍 AI review for the reviewer
- Form and document values side by side
- A score out of 100, where each different finding counts once
- Small spelling and legal-suffix differences are not counted as errors

### 🖥️ Control Center
- How many suppliers are registered, in progress, approved and rejected
- Registration queue, qualifications, compliance and activity monitor
- User access with roles and end dates

### 🤖 Approved Supplier List agent
- Creates approved supplier list entries in Oracle Fusion
- **Dry run** mode checks every step without changing anything

---

## 🛡️ Safety by design

| Risk | What the app does |
|---|---|
| **Wrong or expired document** | It is refused on upload, with the reason |
| **Bank letter written by the supplier** | The issuer is checked; unclear cases go to a person |
| **AI reads a value wrongly** | The supplier checks the form, then a second review compares it with the documents |
| **AI makes the decision** | It cannot. AI advises, a reviewer approves or rejects |
| **Data read in transit** | Sensitive details are encrypted in the browser before they are sent |
| **Documents in log files** | Failed readings are logged with the reason, never with the document |
| **Too much access** | One-time codes, single sign-on, roles and access end dates |

---

## 💼 Benefits

| For | Benefit |
|---|---|
| **Suppliers** | Registration in 6 minutes instead of 60 days, less typing, and mistakes are found before submitting |
| **Reviewers** | Go straight to the differences instead of comparing every field |
| **Procurement** | One view of registrations, qualifications and their status |
| **Audit** | A record of who did what, and when |
| **IT** | Business rules stay in the database; AI workflows can change separately |

---

## 🖼️ Screenshots

### Supplier Registration
| Sign in | Upload documents |
|---|---|
| ![Sign in](assets/screenshots/01-sign-in.jpg) | ![Upload documents](assets/screenshots/02-upload-documents.jpg) |

| Company details | Bank checks |
|---|---|
| ![Company details](assets/screenshots/03-company-details.jpg) | ![Bank checks](assets/screenshots/04-bank-checks.jpg) |

| Work categories | Experience references |
|---|---|
| ![Work categories](assets/screenshots/05-work-categories.jpg) | ![Experience references](assets/screenshots/06-experience-references.jpg) |

| Review and submit | Submitted |
|---|---|
| ![Review and submit](assets/screenshots/07-review-and-submit.jpg) | ![Submitted](assets/screenshots/08-submitted.jpg) |

### Pre-Qualification and Control Center
| Pre-Qualification | Dashboard |
|---|---|
| ![Pre-Qualification](assets/screenshots/09-pre-qualification.jpg) | ![Dashboard](assets/screenshots/10-control-center-dashboard.jpg) |

| Registration queue | AI review |
|---|---|
| ![Registration queue](assets/screenshots/11-registration-queue.jpg) | ![AI review](assets/screenshots/12-ai-review.jpg) |

| Qualifications | Approved Supplier List agent |
|---|---|
| ![Qualifications](assets/screenshots/13-qualifications.jpg) | ![Approved Supplier List agent](assets/screenshots/14-asl-agent.jpg) |

| Activity monitor | User access |
|---|---|
| ![Activity monitor](assets/screenshots/15-activity-monitor.jpg) | ![User access](assets/screenshots/16-user-access.jpg) |

### Small screen
<p>
  <img src="assets/screenshots/17-mobile-dashboard.jpg" width="280" alt="Dashboard on a phone" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/18-mobile-upload.jpg" width="280" alt="Document upload on a phone" />
</p>

---

## 🧱 Tech stack

| Layer | Technology |
|---|---|
| Applications | Oracle APEX 26.2, JavaScript, CSS |
| Business logic | PL/SQL packages in Oracle Database |
| Workflows | n8n |
| AI | Document analysis service and Azure OpenAI |
| ERP | Oracle Fusion |
| Sign-in | One-time e-mail code for new suppliers, single sign-on for existing suppliers and business users |

---

## 👤 Author

[Subhan319](https://github.com/Subhan319)
