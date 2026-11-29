<div align="center">

# Hey, I'm Yevhenii 👋

**Python Developer · RHCE · AWS Certified ×2 · Terraform Associate · Founder & Builder of AQUASOFT**

</div>

---

## About Me

I'm a backend developer, entrepreneur, and business strategist from Ukraine, currently based in Canada.

Four years ago I co-founded **[AQUASOFT](https://aquasoft.kz/)** — a water filtration company in Kazakhstan (Almaty & Astana). I wore every hat: business strategy, operations, and the entire technology stack. As the **sole developer**, I built the full digital infrastructure from scratch — e-commerce platform, CRM, Kaspi / Ozon / Wildberries marketplace integrations, WhatsApp & Telegram automation, online payments, conversion analytics, and all the backend systems that keep the business running day to day.

On the infrastructure side, I'm a **Red Hat Certified Engineer (RHCE)**, **AWS Certified** (Solutions Architect & Developer – Associate) and **HashiCorp Terraform Associate**: I manage Linux servers, automate their configuration with Ansible, describe cloud infrastructure as code with Terraform, and deploy on AWS.

I love building things that people actually use and that make their lives easier. Now I'm looking to bring that same mindset to a team — writing clean backend code, automating the boring parts, and shipping things that matter.

<div align="center">

| 👥 **5,000+** | 📦 **100,000+** | 🚚 **50+** | 🛠️ **4 years** |
|:---:|:---:|:---:|:---:|
| active clients | products sold across Kazakhstan | orders processed daily | built & run solo, still live |

</div>

### ⚡ Right now

- ✅ Just earned **HashiCorp Certified: Terraform Associate (004)**
- 🎯 Next up: **Kubernetes — CKA**
- 🔍 Looking for **backend / Python** and **DevOps** roles in **Canada & Europe**

---

## What I Built at AQUASOFT

**Full-stack business platform** — e-commerce + CRM + multi-marketplace order hub + messaging automation + conversion analytics, built and maintained solo over 4 years.

```mermaid
flowchart LR
    C([Customers]) --> WEB[Django storefront]
    WEB -- clicks & conversions --> AN[Analytics<br/>conversions · CTR<br/>call / WhatsApp clicks]
    K[Kaspi.kz] -- orders --> CORE
    OZ[Ozon] -- orders --> CORE
    WB[Wildberries] -- orders --> CORE
    WEB --> CORE[Django core<br/>orders · CRM · client base]
    AN --> CORE
    CORE --- DB[(PostgreSQL<br/>clients & history)]
    CORE -- tasks --> Q[Celery + Redis<br/>celery-beat]
    Q --> WA[WhatsApp<br/>Green API]
    Q --> AMO[amoCRM]
    Q --> K
    CORE --> TG[Telegram bot<br/>alerts & Excel reports]
    CORE <--> PAY[ePay / Homebank]
    SIP[Sipuni telephony] -- webhooks --> CORE
    CORE --> SRV[Regional service teams<br/>Almaty · Astana · regions]
```

<details open>
<summary><b>Every layer in detail</b></summary>

<br>

| Layer | What I built |
|---|---|
| 🛍️ E-commerce storefront | Product catalog with categories, product cards (photos, specs, reviews from Kaspi), cart and checkout flow |
| 🏪 Kaspi.kz marketplace | Real-time order sync from multiple stores via Kaspi API; regional delivery management across Almaty, Astana and Kazakhstan regions |
| 🟣 Ozon & Wildberries | Incoming orders from Ozon and Wildberries pulled into the same order pipeline as the website and Kaspi — one place to process every sale |
| 📦 Orders & CRM | Full customer lifecycle: order creation, service history, scheduled follow-ups, call logging with outcome tracking — managing 5,000+ clients |
| 🗂️ Client database | Single customer base with full history per client — orders from every channel, service visits, calls, messages and follow-ups |
| 🧰 Regional service | Filter service and maintenance organised by region: in-house teams in Almaty and Astana, plus servicing customers who bought through other marketplaces across Kazakhstan |
| 📈 Conversion analytics | Tracking conversions and channel efficiency, clicks on contact icons, and click-throughs to phone calls, WhatsApp and Telegram — to see which pages and channels actually bring orders |
| 💬 WhatsApp automation | Automated welcome messages and service reminders via Green API; bulk messaging with per-customer delivery tracking |
| 📊 amoCRM pipeline | Auto-creation of contacts and deals in service funnels; synced for both direct and marketplace customers |
| 🤖 Telegram bot | Instant order notifications for managers, on-demand Excel report generation delivered directly to Telegram |
| 💳 Payment processing | Full ePay (Homebank Kazakhstan) acquiring integration: session init, postlink callback, success/failure handling |
| ⚙️ Async task engine | Celery workers + Redis broker + django-celery-beat: service status updates, CRM sync, marketplace polling — all on schedule |
| 🖥️ Custom admin panel | Django Admin extended with Bootstrap modals, AJAX popovers, bulk actions (export, notify, push to CRM) for non-technical managers |
| 📞 Telephony integration | Sipuni webhook for call tracking; full call history tied to customer cards |

</details>

---

## Other Projects

| Project | What it does | Stack |
|---|---|---|
| [kaspi-delivery](https://github.com/IlyenkoJenya/kaspi-delivery) | Telegram bot that auto-tracks Kaspi delivery status and notifies customers | Python, Playwright, OpenAI |
| [telegram-news-bot](https://github.com/IlyenkoJenya/telegram-news-bot) | Aggregates news from multiple sources, summarises with AI, sends daily digest | Python, OpenAI, Telegram |
| [embassy-watcher](https://github.com/IlyenkoJenya/embassy-watcher) | Monitors embassy appointment slots and alerts via Telegram the moment one opens | Python, Selenium |

---

## Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![HCL](https://img.shields.io/badge/HCL-844FBA?style=flat&logo=terraform&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat&logo=yaml&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css&logoColor=white)

**Backend**
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat&logo=celery&logoColor=white)
![celery-beat](https://img.shields.io/badge/celery--beat-37814A?style=flat&logo=celery&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?style=flat&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-6E40C9?style=flat&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn-499848?style=flat&logo=gunicorn&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=flat&logo=jinja&logoColor=white)

**Frontend**
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![AJAX](https://img.shields.io/badge/AJAX-0769AD?style=flat&logoColor=white)
![Django Admin](https://img.shields.io/badge/Django_Admin-092E20?style=flat&logo=django&logoColor=white)

**Databases & Messaging**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logoColor=white)
![SQS / SNS](https://img.shields.io/badge/SQS_%2F_SNS-FF4F8B?style=flat&logoColor=white)

**Infrastructure as Code**
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![HCP Terraform](https://img.shields.io/badge/HCP_Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Ansible Automation Platform](https://img.shields.io/badge/Ansible_Automation_Platform-EE0000?style=flat&logo=ansible&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-E7157B?style=flat&logoColor=white)

**AWS**
![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat&logoColor=black)
![S3](https://img.shields.io/badge/S3-569A31?style=flat&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat&logoColor=black)
![RDS](https://img.shields.io/badge/RDS-527FFF?style=flat&logoColor=white)
![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=flat&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-DD344C?style=flat&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat&logoColor=white)

**Linux & DevOps**
![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-EE0000?style=flat&logo=redhat&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![systemd](https://img.shields.io/badge/systemd-30D475?style=flat&logoColor=black)
![SELinux](https://img.shields.io/badge/SELinux-2E3436?style=flat&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=flat&logo=podman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Marketplaces & Payments**
![Kaspi API](https://img.shields.io/badge/Kaspi_API-F14635?style=flat&logoColor=white)
![Ozon](https://img.shields.io/badge/Ozon-005BFF?style=flat&logoColor=white)
![Wildberries](https://img.shields.io/badge/Wildberries-CB11AB?style=flat&logoColor=white)
![ePay Homebank](https://img.shields.io/badge/ePay_Homebank-00A651?style=flat&logoColor=white)

**Automation, CRM & Messaging**
![Telegram Bot](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=flat&logo=telegram&logoColor=white)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_Green_API-25D366?style=flat&logo=whatsapp&logoColor=white)
![amoCRM](https://img.shields.io/badge/amoCRM-1F5FFF?style=flat&logoColor=white)
![Sipuni](https://img.shields.io/badge/Sipuni_Telephony-FF6600?style=flat&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logoColor=white)

**Analytics**
![Conversion tracking](https://img.shields.io/badge/Conversion_tracking-0F9D58?style=flat&logoColor=white)
![Click tracking](https://img.shields.io/badge/Click--to--call_%2F_WhatsApp_tracking-0F9D58?style=flat&logoColor=white)
![Excel reports](https://img.shields.io/badge/Excel_reports-217346?style=flat&logoColor=white)

---

## Certifications

<p>
<a href="https://www.credly.com/badges/a0f8ea6a-e4c4-4d75-9f40-35eb2e64b9ee/public_url"><img src="https://images.credly.com/size/110x110/images/6f614b71-3f2e-488e-8b29-71e90d4dbf80/blob" width="28" height="28" align="center" alt="HashiCorp Certified: Terraform Associate (004)"></a>&nbsp; <b>HashiCorp Certified: Terraform Associate (004)</b> — HashiCorp · <i>Issued Nov 2026 · Expires Nov 2028</i>
<br>
<a href="https://www.credly.com/badges/842a16e2-313a-4ab7-93fa-ee45860f0c7a/public_url"><img src="https://images.credly.com/size/110x110/images/bea533f4-c585-4240-9b7f-3d20c4fdb489/blob" width="28" height="28" align="center" alt="Red Hat Certified Engineer (RHCE)"></a>&nbsp; <b>Red Hat Certified Engineer (RHCE) in Ansible</b> — Red Hat · <i>Issued Nov 2026 · Expires Nov 2029</i>
<br>
<a href="https://www.credly.com/badges/3139be74-baec-45e5-8647-f5d62457ee9c/public_url"><img src="https://images.credly.com/size/110x110/images/81c20b11-1206-4b1d-b87e-707581fe0c44/blob" width="28" height="28" align="center" alt="Red Hat Certified Advanced System Administrator in Ansible"></a>&nbsp; <b>Red Hat Certified Advanced System Administrator in Ansible</b> — Red Hat · <i>Issued Nov 2026 · Expires Nov 2029</i>
<br>
<a href="https://www.credly.com/badges/ff8688b9-6a2c-4b58-ac5b-d98e1f736dc7/public_url"><img src="https://images.credly.com/size/110x110/images/572de0ba-2c59-4816-a59d-b0e1687e45ee/image.png" width="28" height="28" align="center" alt="Red Hat Certified System Administrator (RHCSA)"></a>&nbsp; <b>Red Hat Certified System Administrator (RHCSA)</b> — Red Hat · <i>Issued Oct 2026 · Expires Oct 2029</i>
<br>
<a href="https://www.credly.com/badges/d1bb2add-2d71-47dc-a5fb-409c10ac8fb2/public_url"><img src="https://images.credly.com/size/110x110/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="28" height="28" align="center" alt="AWS Certified Solutions Architect – Associate"></a>&nbsp; <b>AWS Certified Solutions Architect – Associate</b> — Amazon Web Services · <i>Issued Jun 2026 · Expires Jun 2029</i>
<br>
<a href="https://www.credly.com/badges/edfddb56-7d91-4632-a4fd-67496312955b/public_url"><img src="https://images.credly.com/size/110x110/images/b9feab85-1a43-4f6c-99a5-631b88d5461b/image.png" width="28" height="28" align="center" alt="AWS Certified Developer – Associate"></a>&nbsp; <b>AWS Certified Developer – Associate</b> — Amazon Web Services · <i>Issued May 2026 · Expires May 2029</i>
</p>

---

## Get in Touch

- 💼 [LinkedIn](https://www.linkedin.com/in/yevhenii-turash/)
- 🌐 [aquasoft.kz](https://aquasoft.kz/)
- 💻 [LeetCode](https://leetcode.com/u/ilyenko/)
- 🟠 [Reddit](https://www.reddit.com/user/Jealous_March8651/)
- 📬 Open to backend / Python and DevOps roles in Canada & Europe — feel free to reach out!
