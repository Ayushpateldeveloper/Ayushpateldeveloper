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

## 🛠️ Engineering toolkit

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <br><img src="https://skillicons.dev/icons?i=php,py,java,cs,rust,cpp,nodejs,express&perline=4&theme=dark" alt="PHP, Python, Java, C#, Rust, C++, Node.js, Express" height="96"><br>
      <h4>⚙️ Backend &amp; APIs</h4>
      <sub>PHP 8 · Python · Java · C# · Rust · C++<br>Node.js · Express · REST</sub><br><br>
    </td>
    <td width="33%" align="center" valign="top">
      <br><img src="https://skillicons.dev/icons?i=js,ts,react,redux,tailwind,bootstrap,sass,html&perline=4&theme=dark" alt="JavaScript, TypeScript, React, Redux, Tailwind, Bootstrap, Sass, HTML" height="96"><br>
      <h4>🎨 Frontend &amp; design systems</h4>
      <sub>JavaScript · TypeScript · React · Redux<br>Tailwind · Bootstrap · Sass · accessible UI</sub><br><br>
    </td>
    <td width="33%" align="center" valign="top">
      <br><img src="https://skillicons.dev/icons?i=dotnet,visualstudio,flutter,androidstudio&perline=4&theme=dark" alt=".NET, Visual Studio, Flutter, Android Studio" height="46"><br>
      <img src="https://skillicons.dev/icons?i=mysql,mongodb,firebase,linux&perline=4&theme=dark" alt="MySQL, MongoDB, Firebase, Linux" height="46"><br>
      <h4>🖥️ Desktop, mobile &amp; data</h4>
      <sub>C# / .NET Windows apps · Flutter · Android<br>MySQL · SQL Server · MongoDB</sub><br><br>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <br>
      <img src="https://img.shields.io/badge/RAG-0E1A2B?style=for-the-badge&logo=databricks&logoColor=E2C48A" alt="RAG">
      <img src="https://img.shields.io/badge/LLM%20agents-0E1A2B?style=for-the-badge&logo=openai&logoColor=E2C48A" alt="LLM agents"><br>
      <img src="https://img.shields.io/badge/Document%20AI-0E1A2B?style=for-the-badge&logo=googledocs&logoColor=E2C48A" alt="Document AI">
      <img src="https://img.shields.io/badge/Claude%20Code-0E1A2B?style=for-the-badge&logo=anthropic&logoColor=E2C48A" alt="Claude Code"><br>
      <h4>🤖 AI &amp; automation</h4>
      <sub>RAG over company data · document reading<br>mail and WhatsApp bots · multi-agent coding</sub><br><br>
    </td>
    <td width="33%" align="center" valign="top">
      <br>
      <img src="https://img.shields.io/badge/AutoCAD-0E1A2B?style=for-the-badge&logo=autodesk&logoColor=E2C48A" alt="AutoCAD">
      <img src="https://img.shields.io/badge/Revit-0E1A2B?style=for-the-badge&logo=autodesk&logoColor=E2C48A" alt="Revit"><br>
      <img src="https://skillicons.dev/icons?i=figma,blender,ps&theme=dark" alt="Figma, Blender, Photoshop" height="40"><br>
      <h4>📐 CAD &amp; visual</h4>
      <sub>AutoCAD and Revit automation · drawing QA<br>Figma · Blender · Photoshop</sub><br><br>
    </td>
    <td width="33%" align="center" valign="top">
      <br><img src="https://skillicons.dev/icons?i=docker,aws,gcp,git,github,postman,vscode,windows&perline=4&theme=dark" alt="Docker, AWS, Google Cloud, Git, GitHub, Postman, VS Code, Windows" height="96"><br>
      <h4>☁️ Cloud &amp; delivery</h4>
      <sub>Docker · AWS · Google Cloud · Firebase<br>Git · GitHub · Postman</sub><br><br>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Manufacturing%20ERP-B8893B?style=flat-square&labelColor=0E1A2B" alt="Manufacturing ERP">
  <img src="https://img.shields.io/badge/Domain-Indian%20payroll%20(PF%20·%20ESI%20·%20gratuity)-B8893B?style=flat-square&labelColor=0E1A2B" alt="Indian payroll compliance">
  <img src="https://img.shields.io/badge/Domain-BOQ%20%26%20tendering-B8893B?style=flat-square&labelColor=0E1A2B" alt="BOQ and tendering">
  <img src="https://img.shields.io/badge/Domain-Construction%20billing-B8893B?style=flat-square&labelColor=0E1A2B" alt="Construction billing">
  <img src="https://img.shields.io/badge/Speaks-English%20·%20Hindi%20·%20Gujarati-B8893B?style=flat-square&labelColor=0E1A2B" alt="English, Hindi, Gujarati">
</p>

<br>

## 📈 GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ayushpateldeveloper/Ayushpateldeveloper/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Ayushpateldeveloper/Ayushpateldeveloper/output/snake.svg" alt="Contribution graph being painted by a snake" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Ayushpateldeveloper&theme=github_dark" alt="Contribution details" width="100%">
</p>

<table align="center">
  <tr>
    <td width="50%" align="center"><img src="https://streak-stats.demolab.com?user=Ayushpateldeveloper&background=0E1A2B&ring=B8893B&fire=E2C48A&currStreakLabel=E2C48A&sideNums=FFFFFF&sideLabels=C3CCD8&dates=8B97A8&currStreakNum=FFFFFF&stroke=1F2D42&border=B8893B&border_radius=12" alt="Contribution streak" width="100%"></td>
    <td width="50%" align="center"><img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Ayushpateldeveloper&theme=github_dark" alt="Top languages by commit" width="100%"></td>
  </tr>
</table>

<br>

## 📂 Public repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📧 <a href="https://github.com/Ayushpateldeveloper/auto_mail">auto_mail</a></h4>
      <sub>Automatic email sending, built in PHP.</sub><br><br>
      <img src="https://img.shields.io/github/languages/top/Ayushpateldeveloper/auto_mail?style=flat-square&color=0E1A2B" alt="Top language">
      <img src="https://img.shields.io/github/last-commit/Ayushpateldeveloper/auto_mail?style=flat-square&color=B8893B" alt="Last commit">
      <img src="https://img.shields.io/github/stars/Ayushpateldeveloper/auto_mail?style=flat-square&color=0E1A2B" alt="Stars">
    </td>
    <td width="50%" valign="top">
      <h4>💬 <a href="https://github.com/Ayushpateldeveloper/whatsapp_marketing">whatsapp_marketing</a></h4>
      <sub>WhatsApp marketing automation, built in PHP.</sub><br><br>
      <img src="https://img.shields.io/github/languages/top/Ayushpateldeveloper/whatsapp_marketing?style=flat-square&color=0E1A2B" alt="Top language">
      <img src="https://img.shields.io/github/last-commit/Ayushpateldeveloper/whatsapp_marketing?style=flat-square&color=B8893B" alt="Last commit">
      <img src="https://img.shields.io/github/stars/Ayushpateldeveloper/whatsapp_marketing?style=flat-square&color=0E1A2B" alt="Stars">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 <a href="https://github.com/Ayushpateldeveloper/Php-Admin-Dashboard">Php-Admin-Dashboard</a></h4>
      <sub>Admin dashboard in PHP.</sub><br><br>
      <img src="https://img.shields.io/github/languages/top/Ayushpateldeveloper/Php-Admin-Dashboard?style=flat-square&color=0E1A2B" alt="Top language">
      <img src="https://img.shields.io/github/last-commit/Ayushpateldeveloper/Php-Admin-Dashboard?style=flat-square&color=B8893B" alt="Last commit">
      <img src="https://img.shields.io/github/stars/Ayushpateldeveloper/Php-Admin-Dashboard?style=flat-square&color=0E1A2B" alt="Stars">
    </td>
    <td width="50%" valign="top">
      <h4>🧩 <a href="https://github.com/Ayushpateldeveloper/Mini-Projects-AyuPatel">Mini-Projects-AyuPatel</a></h4>
      <sub>Small projects in HTML, CSS, JavaScript and Sass.</sub><br><br>
      <img src="https://img.shields.io/github/languages/top/Ayushpateldeveloper/Mini-Projects-AyuPatel?style=flat-square&color=0E1A2B" alt="Top language">
      <img src="https://img.shields.io/github/last-commit/Ayushpateldeveloper/Mini-Projects-AyuPatel?style=flat-square&color=B8893B" alt="Last commit">
      <img src="https://img.shields.io/github/stars/Ayushpateldeveloper/Mini-Projects-AyuPatel?style=flat-square&color=0E1A2B" alt="Stars">
    </td>
  </tr>
</table>

<sub>The systems in the case studies were built for employers and clients, so their code lives in private repositories.</sub>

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
