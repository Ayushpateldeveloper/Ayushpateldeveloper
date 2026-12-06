<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0E1A2B,100:B8893B&height=230&section=header&text=Ayush%20Patel&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=Lead%20Software%20Developer%20%C2%B7%20AI%20Automation%20%C2%B7%20Enterprise%20Systems&descAlignY=58&descSize=18" alt="Ayush Patel, Lead Software Developer, AI automation and enterprise systems" width="100%">
</p>

<h3 align="center">I turn slow, manual business processes into software that runs on its own.</h3>

<p align="center">
  5+ years shipping production systems for a cable manufacturer, a design and construction firm and my own studio.<br>
  RAG pipelines, CAD automation, ERP and payroll, workflow bots. Architecture to deployment, owned end to end.
</p>

<p align="center">
  <a href="https://linkedin.com/in/ayushpateldeveloper"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:Ayushpateldeveloper@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-B8893B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-Remote%20roles-0E1A2B?style=for-the-badge&logo=googleearth&logoColor=white" alt="Open to remote roles">
</p>

<br>

<table align="center">
  <tr>
    <td align="center" width="25%"><h1>5+</h1><sub>years building<br>production software</sub></td>
    <td align="center" width="25%"><h1>3</h1><sub>industries: manufacturing,<br>construction, services</sub></td>
    <td align="center" width="25%"><h1>100s</h1><sub>of RFQ pages per tender<br>read by AI, not people</sub></td>
    <td align="center" width="25%"><h1>40</h1><sub>working screens in one<br>HR &amp; payroll suite</sub></td>
  </tr>
</table>

---

## ⚡ Flagship system: from customer RFQ to BOQ

Customers send tenders in several languages, often hundreds of pages long. Engineers used to read them line by line to build a Bill of Quantities. I designed and built a **retrieval-augmented (RAG) system** that does the reading, grounds every line in the company's own product knowledge, and hands engineers a BOQ to review instead of a PDF to retype.

```mermaid
flowchart LR
    A["📄 Customer RFQ<br/>multilingual · 100s of pages"] --> B["🔍 Extraction<br/>text · tables · quantities"]
    B --> D["🤖 Retrieve and match<br/>LLM + company data"]
    K[("📚 Company knowledge base<br/>products · specs · past BOQs")] --> D
    D --> E["📊 Draft BOQ<br/>items · sizes · quantities"]
    E --> F["✅ Engineer review<br/>approve · edit · export"]

    classDef step fill:#0E1A2B,stroke:#B8893B,color:#ffffff,stroke-width:1.5px
    classDef kb fill:#F7F1E6,stroke:#B8893B,color:#0E1A2B,stroke-width:1.5px
    classDef done fill:#B8893B,stroke:#0E1A2B,color:#ffffff,stroke-width:1.5px
    class A,B,D,E step
    class K kb
    class F done
```

<br>

## 🏗️ Case studies

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📐 CAD drawing automation</h3>
      <sub><b>Shah &amp; Talati</b> · design and construction</sub>
      <p><b>Problem:</b> drawings were produced and checked by hand in AutoCAD and Revit.</p>
      <p><b>Built:</b> automation that creates repetitive drawings, plus a checker that flags errors before a drawing is issued.</p>
      <p><img src="https://img.shields.io/badge/AutoCAD-E51050?style=flat-square&logo=autodesk&logoColor=white" alt="AutoCAD"> <img src="https://img.shields.io/badge/Revit-186BFF?style=flat-square&logo=autodesk&logoColor=white" alt="Revit"> <img src="https://img.shields.io/badge/Drawing%20QA-0E1A2B?style=flat-square" alt="Drawing QA"></p>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 Billing &amp; bill checking</h3>
      <sub><b>Shah &amp; Talati</b> · design and construction</sub>
      <p><b>Problem:</b> bills were verified by hand, line by line.</p>
      <p><b>Built:</b> an automated billing and bill-checking flow that runs the cross-checks and surfaces only the mismatches for a person to look at.</p>
      <p><img src="https://img.shields.io/badge/Billing-B8893B?style=flat-square" alt="Billing"> <img src="https://img.shields.io/badge/Automation-0E1A2B?style=flat-square" alt="Automation"></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📬 AI mail segregator</h3>
      <sub><b>Suyog Electricals</b> · cable manufacturing</sub>
      <p><b>Problem:</b> one inbox mixed enquiries, orders, vendor mail and noise.</p>
      <p><b>Built:</b> an AI classifier that sorts each mail to the right place and sends automatic replies where a standard answer fits.</p>
      <p><img src="https://img.shields.io/badge/LLM-0E1A2B?style=flat-square" alt="LLM"> <img src="https://img.shields.io/badge/Auto--reply-B8893B?style=flat-square&logo=gmail&logoColor=white" alt="Auto-reply"></p>
    </td>
    <td width="50%" valign="top">
      <h3>🪪 AI job card reader</h3>
      <sub><b>Suyog Electricals</b> · cable manufacturing</sub>
      <p><b>Problem:</b> job cards were filled on paper and typed again into the system.</p>
      <p><b>Built:</b> an AI reader that pulls the job details off the card and turns them into structured records.</p>
      <p><img src="https://img.shields.io/badge/Document%20AI-0E1A2B?style=flat-square" alt="Document AI"> <img src="https://img.shields.io/badge/OCR-B8893B?style=flat-square" alt="OCR"></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📏 Reverse quantity engine</h3>
      <sub><b>Suyog Electricals</b> · cable manufacturing</sub>
      <p><b>Problem:</b> raw material is bought in kg and barrels, but cable ships in metres and km.</p>
      <p><b>Built:</b> an automatic reverse calculation that converts purchase units into shippable length, so planning no longer lives in spreadsheets.</p>
      <p><img src="https://img.shields.io/badge/Manufacturing-0E1A2B?style=flat-square" alt="Manufacturing"> <img src="https://img.shields.io/badge/kg%20%E2%86%92%20km-B8893B?style=flat-square" alt="kg to km"></p>
    </td>
    <td width="50%" valign="top">
      <h3>💬 WhatsApp operations bot</h3>
      <sub><b>Suyog Electricals</b> · cable manufacturing</sub>
      <p><b>Problem:</b> scrap records and routine office requests lived in chats and on paper.</p>
      <p><b>Built:</b> WhatsApp automation where staff log scrap and trigger internal office tasks from the app they already use.</p>
      <p><img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp"> <img src="https://img.shields.io/badge/Workflow-0E1A2B?style=flat-square" alt="Workflow"></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🏭 Manufacturing ERP for Gujarat SMEs</h3>
      <sub><b>Alyanka</b> · my studio's flagship product</sub>
      <p>A modular ERP for cable and electrical manufacturers: HR and payroll, inventory, purchase, accounts, CRM, quality, maintenance and logistics. The <b>HR and payroll suite alone is 10 modules and 40 working screens</b>, with Indian statutory rules built in (PF, ESI, gratuity, bonus, labour-code wages). I wrote its design system and build it with parallel AI coding agents, with automated lint, load and layout checks on every page.</p>
      <p><img src="https://img.shields.io/badge/PHP%208-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8"> <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code"></p>
    </td>
  </tr>
</table>

<br>

## 🧭 Career path

```mermaid
flowchart LR
    S["🎓 2020–24<br/>B.E. Information Technology<br/>CGPA 8.68"] --> A["🚀 2021 → now<br/>Founder & Tech Lead<br/>Alyanka studio"]
    A --> B["⚙️ 2023 → 2026<br/>Software Developer<br/>Suyog Electricals"]
    B --> C["🏗️ 2026 → now<br/>Lead Software Developer<br/>Shah & Talati"]

    classDef past fill:#F7F1E6,stroke:#B8893B,color:#0E1A2B,stroke-width:1.5px
    classDef now fill:#0E1A2B,stroke:#B8893B,color:#ffffff,stroke-width:2px
    class S,B past
    class A,C now
```

<br>

## 🧠 How I work

| Principle | In practice |
|---|---|
| **Start from the process, not the tech** | I sit with the people doing the manual work first, then automate the slowest step. |
| **Machines read, experts approve** | AI drafts the BOQ, the bill check, the drawing check. A person signs off. |
| **Grounded AI over clever AI** | Retrieval from the company's own data beats a model guessing. Answers trace back to a source. |
| **Own it end to end** | Architecture, database, UI, deployment and support, without hand-offs that lose context. |
| **AI-native delivery** | I plan, build and verify with coding agents, so one engineer ships what used to need a team. |

<br>

## 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,js,ts,py,cs,java,rust,cpp,dart,html,css,sass&perline=12" alt="PHP, JavaScript, TypeScript, Python, C#, Java, Rust, C++, Dart, HTML, CSS, Sass"><br>
  <img src="https://skillicons.dev/icons?i=flutter,react,nodejs,express,tailwind,bootstrap,redux,mysql,mongodb,docker,aws,firebase&perline=12" alt="Flutter, React, Node.js, Express, Tailwind, Bootstrap, Redux, MySQL, MongoDB, Docker, AWS, Firebase"><br>
  <img src="https://skillicons.dev/icons?i=git,github,postman,figma,androidstudio,vscode,blender,ps,linux&perline=12" alt="Git, GitHub, Postman, Figma, Android Studio, VS Code, Blender, Photoshop, Linux">
</p>

| Area | Technologies |
|---|---|
| **Backend** | PHP 8 · Python · Java · C# · Rust · C++ · Node.js · Express |
| **Frontend** | JavaScript · TypeScript · React · Redux · Tailwind CSS · Bootstrap · Sass |
| **Desktop &amp; mobile** | C# / .NET Windows apps · Flutter (Dart) · Android |
| **Data** | SQL · MySQL · SQL Server · MongoDB |
| **AI &amp; automation** | RAG systems · document AI · LLM classifiers · WhatsApp and mail bots · Claude Code, multi-agent coding |
| **CAD** | AutoCAD and Revit automation |
| **Cloud** | Docker · AWS · Firebase · Google Cloud · Git |
| **Domain** | Manufacturing ERP · Indian payroll compliance · BOQ and tendering · construction billing |
| **Spoken** | English · Hindi · Gujarati |

<br>

## 📂 Public repositories

| Project | What it is |
|---|---|
| [auto_mail](https://github.com/Ayushpateldeveloper/auto_mail) | Automatic email sending, built in PHP |
| [whatsapp_marketing](https://github.com/Ayushpateldeveloper/whatsapp_marketing) | WhatsApp marketing automation, built in PHP |
| [Php-Admin-Dashboard](https://github.com/Ayushpateldeveloper/Php-Admin-Dashboard) | Admin dashboard in PHP |
| [Mini-Projects-AyuPatel](https://github.com/Ayushpateldeveloper/Mini-Projects-AyuPatel) | Small projects in HTML, CSS, JavaScript and Sass |

<sub>The systems above were built for employers and clients, so their code lives in private repositories.</sub>

<br>

## 🤝 Let's build something

<p align="center">
  Open to <b>remote senior, lead and founding-engineer roles</b> where internal tools, AI automation or ERP-scale systems matter.<br>
  Async-first, written communication, comfortable across time zones.
</p>

<p align="center">
  <a href="mailto:Ayushpateldeveloper@gmail.com"><img src="https://img.shields.io/badge/Start%20a%20conversation-0E1A2B?style=for-the-badge&logo=gmail&logoColor=B8893B" alt="Start a conversation"></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:B8893B,100:0E1A2B&height=110&section=footer" alt="" width="100%">
</p>
