<h1 align="center">AI Supplier Registration</h1>
<p align="center"><b>An enterprise application built with Oracle APEX.</b><br/>Suppliers upload their documents. AI fills in the form. People approve.</p>

<p align="center"><img src="assets/60-days-to-6-minutes.jpg" alt="Supplier registration: from 60 days to 6 minutes" width="900" /></p>

<p align="center">
  <img src="https://img.shields.io/badge/Oracle%20APEX-26.2-F80000?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/Oracle%20Database-C74634?style=for-the-badge&logo=oracle&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure%20OpenAI-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Oracle%20Process%20Automation-OPA-C74634?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Oracle%20Integration%20Cloud-OIC-C74634?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Oracle%20Fusion-ERP-16233D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OCI-Virtual%20Machine-F80000?style=for-the-badge" />
</p>

<p align="center"><a href="assets/video/supplier-registration-demo.mp4"><b>🎬 Watch the full video</b></a> &nbsp;·&nbsp; about 100 seconds, no sound · highlights below</p>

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

**AI Supplier Registration** reads the documents first. It fills in the form, checks the documents while the supplier is still there, and gives the reviewer feedback, a recommendation and a clear list of differences. After a person approves, the approved supplier is created in Oracle Fusion automatically.

---

## 🅰️ Built with Oracle APEX

All three applications are built in **Oracle APEX**, Oracle's low-code platform. APEX provides the pages, security and sessions; PL/SQL, JavaScript and CSS add the custom experience.

| What I needed | How it is done in APEX |
|---|---|
| **A guided registration form** | One page with a step-by-step flow, updated without reloading |
| **Sign-in for new suppliers** | Custom authentication scheme with a one-time e-mail code |
| **Sign-in for business users** | Single sign-on through APEX social sign-in |
| **Access by role** | APEX authorization schemes backed by PL/SQL |
| **AI results on the page** | Ajax callbacks that call PL/SQL and the n8n workflows |
| **Data kept safe until submit** | APEX collections hold the supplier's answers and files |
| **A modern look, also on phones** | Universal Theme with custom CSS and JavaScript |
| **Protection in the browser** | Content Security Policy and encrypted uploads |

---

## 🧩 Three connected apps

| App | For | What it does |
|---|---|---|
| **1. Supplier Registration** | New suppliers | Upload documents, check the details AI filled in, choose work categories, submit |
| **2. Supplier Pre-Qualification** | Suppliers already in the ERP | Request new work categories without registering again |
| **3. Control Center** | Business users | See every registration, read the AI feedback and recommendation, follow each approval |

---

## ⚙️ How it works

```mermaid
flowchart LR
    A["🏢 New supplier"] --> B["📝 Supplier<br/>Registration"]
    C["🔁 Existing supplier"] --> D["📋 Pre-Qualification"]
    B --> E
    D --> E
    subgraph VM["☁️ n8n on an OCI virtual machine"]
        E["📎 Read and check<br/>the documents"] --> F["🤖 AI review bot<br/>score · feedback · recommendation"]
    end
    F --> G{"🧑‍💼 Approval<br/>Oracle Process<br/>Automation (OPA)"}
    G -->|"approved"| H["🔗 Oracle Integration<br/>Cloud (OIC)"]
    G -->|"rejected"| I["✋ Closed with a reason"]
    H --> J["✅ Approved Supplier List<br/>in Oracle Fusion"]
```

1. **The supplier signs in** with a one-time e-mail code. Existing suppliers use single sign-on.
2. **Documents are checked on upload**: right type, readable and in date.
3. **AI fills in the form** and suggests work categories. The supplier checks everything and submits.
4. **The AI review bot analyzes the documents**, compares them with the form, and gives a score, feedback and a recommendation.
5. **A person approves or rejects** in Oracle Process Automation (OPA), with the AI findings at hand.
6. **After approval, Oracle Integration Cloud (OIC)** connects to Oracle Fusion.
7. **The approved supplier is created** in the Approved Supplier List in Oracle Fusion.

<p align="center"><img src="assets/approval-flow.jpg" alt="AI review bot, OPA approval, OIC integration and Oracle Fusion Approved Supplier List" width="900" /></p>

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

### 🔍 AI feedback and recommendation
- The bot analyzes the documents and writes its feedback for the reviewer
- It recommends one of three outcomes, based on the data quality score:

| Score | Recommendation |
|---|---|
| 90–100 | **Highly Recommended** |
| 85–89 | **Recommended** |
| Below 85 | **Not Recommended** |

- Form and document values side by side
- A score out of 100, where each different finding counts once
- Small spelling and legal-suffix differences are not counted as errors

### 🖥️ Control Center
- How many suppliers are registered, in progress, approved and rejected
- Registration queue, qualifications, compliance and activity monitor
- User access with roles and end dates

### ✅ Approval and Oracle Fusion
- Approval runs in **Oracle Process Automation (OPA)**
- **Oracle Integration Cloud (OIC)** connects the approved request to Oracle Fusion
- The supplier is added to the **Approved Supplier List** for the approved work categories
- **Dry run** mode checks every step without changing anything

---

## 🛡️ Safety by design

| Risk | What the app does |
|---|---|
| **Wrong or expired document** | It is refused on upload, with the reason |
| **Bank letter written by the supplier** | The issuer is checked; unclear cases go to a person |
| **AI reads a value wrongly** | The supplier checks the form, then a second review compares it with the documents |
| **AI makes the decision** | It cannot. AI recommends, a person approves or rejects in OPA |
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
| AI workflows | n8n, deployed on an Oracle Cloud Infrastructure (OCI) virtual machine |
| Approval | Oracle Process Automation (OPA) |
| Integration | Oracle Integration Cloud (OIC) |
| AI | Document analysis service and Azure OpenAI |
| ERP | Oracle Fusion, Approved Supplier List |
| Sign-in | One-time e-mail code for new suppliers, single sign-on for existing suppliers and business users |

---

## 🎓 Skills shown in this project

| Area | Skills |
|---|---|
| **Oracle APEX** | Multi-app design, custom authentication, authorization, Ajax callbacks, responsive pages |
| **Database** | PL/SQL packages, JSON processing |
| **Front end** | JavaScript, CSS, step-by-step user experience |
| **AI** | Document reading, data extraction, prompt rules, scoring and recommendations |
| **Automation** | n8n workflows on an OCI virtual machine |
| **Oracle Cloud** | Approval with OPA, integration with OIC, Oracle Fusion suppliers |
| **Security** | One-time codes, single sign-on, encryption, audit history |

---

## 👤 Author

**[Subhan319](https://github.com/Subhan319)** · Oracle APEX, AI automation and Oracle Fusion integration

Do you have a question about this project, or a similar idea? I am happy to talk about it.
