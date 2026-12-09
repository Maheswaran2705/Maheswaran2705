<!-- ============================== HEADER ============================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:0ea5e9&height=180&section=header&text=Maheswaran%20M&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Full%20Stack%20Engineer%20%E2%80%A2%20UI%20%E2%86%92%20API%20%E2%86%92%20DB%20%E2%86%92%20Cloud&descAlignY=58&descSize=16" width="100%"/>

<a href="https://github.com/Maheswaran2705">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=620&lines=I+ship+complete+products%2C+not+just+screens.;React+%2F+Next.js+%E2%86%92+FastAPI+%E2%86%92+MySQL+%E2%86%92+AWS;Messy+business+workflows+%E2%86%92+clean+software.;Currently+running+a+real-estate+platform+in+prod." alt="Typing intro"/>
</a>

<br/>

<a href="https://www.linkedin.com/in/mahes27/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="https://leetcode.com/Mahes-M"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black"/></a>
<a href="https://hackerrank.com/Mahes-M"><img src="https://img.shields.io/badge/HackerRank-00EA64?style=flat-square&logo=hackerrank&logoColor=black"/></a>
<img src="https://img.shields.io/badge/📍_Bengaluru,_India-0f172a?style=flat-square"/>
<img src="https://komarev.com/ghpvc/?username=Maheswaran2705&style=flat-square&color=0ea5e9&label=profile+views"/>

</div>

---

## `$ whoami`

```yaml
name:        Maheswaran M
role:        Associate Frontend Developer @ MakeMyStay Realty   # but I own the whole stack
based_in:    Bengaluru, India
ships:       [ React/Next.js UIs, FastAPI services, MySQL schemas, AWS deployments ]
known_for:   turning CRM, leads, payments & listings into software that doesn't break
in_prod:     a real-estate platform — PG · rentals · buying · plots
previously:  a Flutter app used by 100K+ customers
learning:    [ system design, Kubernetes, Terraform, production engineering ]
ask_me:      "why is this page slow?" — I'll trace it from the browser to the database
```

---

## 🧭 The path a request takes through my code

```mermaid
flowchart LR
    U([👤 User]):::user --> FE[React · Next.js<br/>TypeScript · Tailwind]:::fe
    FE -->|REST| API[FastAPI · Python<br/>SQLAlchemy · Pydantic]:::be
    API --> DB[(MySQL · PostgreSQL<br/>MongoDB)]:::db
    API <-->|XML · Webhooks| INT[Razorpay · Housing.com<br/>99acres]:::int
    API --> INF[AWS EC2 · S3<br/>Nginx · SSL · PM2]:::cloud
    INF --> CI[Docker · GitHub Actions<br/>K8s · Terraform]:::cloud
    CI --> P((🚀 Production)):::prod

    classDef user fill:#0f172a,stroke:#38bdf8,color:#e2e8f0
    classDef fe fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
    classDef be fill:#064e3b,stroke:#34d399,color:#d1fae5
    classDef db fill:#3b0764,stroke:#c084fc,color:#f3e8ff
    classDef int fill:#7c2d12,stroke:#fb923c,color:#ffedd5
    classDef cloud fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef prod fill:#0ea5e9,stroke:#0ea5e9,color:#0f172a
```

<sub>Every box above is something I've built, configured or debugged in a live system.</sub>

---

## 🛠️ Toolbox

<table>
<tr><td><b>Build</b></td><td><img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,html,css&theme=dark"/></td></tr>
<tr><td><b>Serve</b></td><td><img src="https://skillicons.dev/icons?i=py,fastapi,mysql,postgres,mongodb&theme=dark"/></td></tr>
<tr><td><b>Ship</b></td><td><img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,terraform,nginx,linux,githubactions&theme=dark"/></td></tr>
<tr><td><b>Also</b></td><td><img src="https://skillicons.dev/icons?i=flutter,dart,cpp,git,postman,vscode&theme=dark"/></td></tr>
</table>

---

## 🏠 Case Study — MakeMyStay Realty

> **A production real-estate platform for PG listings, rentals, buying and plots, built from the ground up.**

<table>
<tr>
<td width="33%" valign="top">

**🧩 The problem**

Leads arrived from many portals, duplicated across sources, with no clear owner. Listings had to rank on search while staying fresh.

</td>
<td width="33%" valign="top">

**🔧 What I built**

A Next.js frontend, a FastAPI backend, a CRM with lead dedup and assignment, portal and payment integrations, and SEO infrastructure.

</td>
<td width="33%" valign="top">

**🚀 Where it runs**

AWS EC2 + S3 behind Nginx with SSL, served by PM2 and Uvicorn, shipped through Docker and CI/CD.

</td>
</tr>
</table>

<details>
<summary><b>🔍 Full breakdown</b></summary>
<br/>

| Layer | What was built |
| :-- | :-- |
| **Frontend** | Reusable components, responsive dashboards, dynamic routing, filtering and pagination |
| **Backend** | FastAPI + SQLAlchemy services: CRUD, auth, validation, middleware, error handling |
| **CRM** | Lead ingestion, contact management, deduplication, assignment, employee hierarchy, performance tracking |
| **Integrations** | Housing.com and 99acres (XML + webhooks), Razorpay payments |
| **SEO** | Canonical URLs, JSON-LD, XML sitemaps, programmatic landing pages, Next.js caching + revalidation |
| **Infra** | AWS EC2/S3, Nginx, SSL/TLS, PM2, Uvicorn, Docker, CI/CD |

`React` `Next.js` `TypeScript` `FastAPI` `Python` `MySQL` `AWS`

</details>

---

## 📜 Changelog (a.k.a. experience)

```diff
+ v3.0  Mar 2026 → now     Associate Frontend Developer · MakeMyStay Realty
        Own a production real-estate platform end to end: UI, APIs, CRM, integrations, SEO and AWS.
        Debug live issues across frontend, backend, database, cache and infra.

+ v2.0  Sep 2025 → Jan 2026  Software / Full Stack Developer Intern · Percyben (OPC) Pvt. Ltd.
        Contributed to a Flutter app serving 100K+ customers and a React/Next.js admin portal.
        Worked with Kubernetes, Terraform and CI/CD pipelines.

+ v1.0  Jun 2023            Full Stack Development Intern · Gateway Software Solutions
        First full-stack loop: React, Tailwind, FastAPI, MySQL and REST APIs.

! v0.1  May 2025            B.E. Computer Science & Engineering · KIT (Kalaignar Karunanidhi Institute of Technology)
```

---

## 🌐 Live Work

<table>
<tr>
<td width="33%" valign="top">

### 🏠 MakeMyStay Realty
Production real-estate platform: PG, rentals, buying and plots.

`Next.js` `TypeScript` `FastAPI`

<a href="https://github.com/Maheswaran2705/makemystay-froentend"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github"/></a>

</td>
<td width="33%" valign="top">

### 📣 ZenAlpha Media
Site for a Chennai performance-marketing agency (Google Ads, Meta Ads, SEO).

`JavaScript` `Vercel`

<a href="https://zen-alpha-media.vercel.app"><img src="https://img.shields.io/badge/Live-000000?style=flat-square&logo=vercel"/></a>
<a href="https://github.com/Maheswaran2705/zen-alpha-media"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github"/></a>

</td>
<td width="33%" valign="top">

### 💜 Purplix
Agency site for websites, apps, SEO/AEO and digital marketing.

`TypeScript` `Vercel`

<a href="https://purplix-site.vercel.app"><img src="https://img.shields.io/badge/Live-000000?style=flat-square&logo=vercel"/></a>
<a href="https://github.com/Maheswaran2705/purplix-site"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github"/></a>

</td>
</tr>
</table>

---

## 🧪 Side Projects

<table>
<tr>
<td width="50%" valign="top">

### 🍔 [Food Base Management](https://github.com/Maheswaran2705/Food_management)
REST API for food-truck operations: menus, orders, auth and revenue reports.

`FastAPI` `MySQL` `SQLAlchemy` `Pydantic`

</td>
<td width="50%" valign="top">

### 🎓 [College Pass System](https://github.com/Maheswaran2705/kit-outpass)
QR-based out-pass and OD management with request tracking, faculty messaging and push notifications.

`Node.js` `EJS` `MongoDB`

</td>
</tr>
</table>

---

## 🧠 How I work

| | |
| :-- | :-- |
| **Ship, then sharpen** | A working feature in prod beats a perfect one in a branch. |
| **Own the whole bug** | If it breaks, I follow it through every layer: browser, API, DB, cache, server. |
| **Boring is a feature** | Clean schemas and predictable APIs outlive clever code. |
| **Business first** | I learn the workflow (leads, payments, listings) before I write the code. |

---

## 📊 GitHub in numbers

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=Maheswaran2705&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Maheswaran2705&layout=compact&hide_border=true&theme=tokyonight&langs_count=6&exclude_repo=todo-flutter,calculator,finger-tap-game,resturant-menu"/>
<br/>
<img src="https://streak-stats.demolab.com?user=Maheswaran2705&theme=tokyonight&hide_border=true"/>
<br/>
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Maheswaran2705&theme=tokyo-night&hide_border=true&area=true"/>
</div>

---

## 🎖️ Certifications

`☁️ AWS Cloud` · `🧠 Applied AI with Deep Learning — IBM` · `🌐 Computer Networking — Google` · `🟨 JavaScript — HackerRank` · `🐍 Python — Infosys Springboard` · `📊 Data Science — Besant Technologies`

---

<div align="center">

### Have a messy workflow that needs to become software? Let's talk.

<a href="https://www.linkedin.com/in/mahes27/"><img src="https://img.shields.io/badge/Let's_build_something-0ea5e9?style=for-the-badge&logo=linkedin&logoColor=white"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%"/>

</div>
