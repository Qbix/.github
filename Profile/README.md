# 🌐 Qbix Platform

**Empowering People. Uniting Communities.**

Qbix is the world's **Social Operating System** — a free, open-source, unified alternative to Big Tech platforms. Over 10 years in the making, it gives any organization the infrastructure to build apps that connect people, handle real-time collaboration, and scale to millions of users, without surrendering data, identity, or brand to a centralized corporation.

> *"We aim to do to Facebook and Google what the Web did to AOL and CompuServe."*

[![Qbix Logo](https://qbix.com/img/logo_big.png)](https://qbix.com)

**8 million+ people · 95+ countries · AGPL-3.0 · 80 repositories**

---

## 📋 Table of Contents

1. [What Is Qbix?](#-what-is-qbix)
2. [The Plugin Architecture](#-the-plugin-architecture)
3. [Core Plugins](#-core-plugins)
4. [Features Out of the Box](#-features-out-of-the-box)
5. [For Businesses & Startups](#-for-businesses--startups)
6. [For Developers & Teams](#-for-developers--teams)
7. [For Designers](#-for-designers)
8. [For Interactive Marketing Agencies](#-for-interactive-marketing-agencies)
9. [Technology Stack](#-technology-stack)
10. [Screenshots & Videos](#-screenshots--videos)
11. [Get Started](#-get-started)

---

## 🧠 What Is Qbix?

A graphical operating system gave developers a common language of windows, buttons, menus and files — so they could reason on a higher level and ship faster, while users gained a consistent experience across every application. Qbix does the same thing for **social web development**.

Instead of reinventing user accounts, real-time messaging, notifications, invitations, access control, and payments in every new project, you build with Qbix's reusable parts. Speak with your clients in terms of **apps, communities, roles, invitations, real-time updates, videoconferencing, credits, rewards, and payments** — not HTTP verbs and database schemas.

It runs on every device — desktop browsers, tablet browsers, mobile browsers, native iOS (Cordova), and native Android (Cordova) — and integrates with email address books, mobile contacts, and Facebook friend lists right out of the box.

The deeper goal is structural: move the Web from [Feudalism to a Free Market](https://qbix.com/QBUX/whitepaper.html#Distributed-Operating-System). Foster an open, permissionless ecosystem where any startup or existing organization is in charge of its own data, identity, relationships and brand.

---

## 🧩 The Plugin Architecture

Qbix is organized around a lightweight core framework (`Platform`) and a growing ecosystem of **plugins** — self-contained, installable modules that each add a coherent area of functionality. Plugins can depend on each other, override each other's behavior, and be packaged and shared. The installer tracks versions and migrations across every app and plugin in the stack.

The pinned repositories represent the essential plugins. There are currently **80 public repositories** in this organization.

---

## 🔌 Core Plugins

| Plugin | Description | Repo |
|---|---|---|
| **Platform** | The core framework: routing, streams, tools, themes, CLI installer | [Qbix/Platform](https://github.com/Qbix/Platform) |
| **Users** | User registration, login, sessions, pseudonymous identity, signed requests | [Qbix/Users](https://github.com/Qbix/Users) |
| **Streams** | Real-time collaborative streams: posting, subscriptions, access control, forks | [Qbix/Streams](https://github.com/Qbix/Streams) |
| **Assets** | Credits, badges, leaderboards, payment processor integration (Stripe etc.) | [Qbix/Assets](https://github.com/Qbix/Assets) |
| **Media** | Video, audio, livestreaming, web-based videoconferencing | [Qbix/Media](https://github.com/Qbix/Media) |
| **Communities** | Groups, roles, subchapters, membership management | [Qbix/Communities](https://github.com/Qbix/Communities) |
| **Calendars** | Events, scheduling, calendar feeds | [Qbix/Calendars](https://github.com/Qbix/Calendars) |
| **Places** | Location-aware features, maps, geospatial queries | [Qbix/Places](https://github.com/Qbix/Places) |
| **AI** | Social AI integration for community engagement | [Qbix/AI](https://github.com/Qbix/AI) |
| **Telegram** | Telegram bot and channel integration | [Qbix/Telegram](https://github.com/Qbix/Telegram) |
| **EngageUsers** | Example app: leveraging Social AI in communities | [Qbix/EngageUsers](https://github.com/Qbix/EngageUsers) |

---

## ✨ Features Out of the Box

A partial list of what you get without writing infrastructure code:

**Identity & Social**
- User signup via email, mobile number, or Facebook
- One-step viral invitation system via SMS, email, or Facebook
- Address book and contact list import
- Pseudonymous or named profiles

**Real-Time Collaboration**
- Streams: the core abstraction. Like Unix files, but social — they support joining, leaving, posting messages, real-time updates, subscriptions, and granular access control
- Socket.io-based live updates; caches that almost never go stale
- In-app chat and messaging
- Web-based videoconferencing and Facebook livestreaming

**Community Infrastructure**
- Groups, subchapters, roles and permissions
- Events and calendars
- Location-based features
- Content and media management

**Commerce & Engagement**
- Credits, badges, leaderboards (Assets plugin)
- Payment processor integration (Stripe and others)
- Virality and engagement metrics (Metrics plugin)
- Notifications: push, email, SMS

**Platform Qualities**
- Runs on desktop, tablet, mobile browser, native iOS, and native Android from a single codebase
- Automatic database sharding for smooth scaling, 99.99% uptime
- OWASP-aligned security practices, fine-grained access control
- Override almost anything; plays nicely with Zend and other frameworks
- Team-friendly: per-developer local config, shared version/migration tracking

---

## 💼 For Businesses & Startups

Use Qbix to build a social app, or turn your existing application into one. If you have an app that people use to do X, Qbix lets you add:

- **User signup** that just works — email, mobile, or Facebook, with all the security edge cases already handled
- **Viral invitations** — one-step SMS, email, and Facebook invite flows so growth doesn't depend purely on word of mouth
- **Engagement** — real-time collaboration across every device gives users reasons to come back
- **Monetization** — badges, credits, payment processors, subscriptions
- **Measurement** — virality and engagement analytics built in, alongside Google Analytics integration

Qbix can help you design and build the app, and if your app turns out to be broadly useful, discuss giving it a head start with Qbix's existing user base of 250,000+ monthly active users.

🔗 [Learn more](https://qbix.com/platform/welcome/business)

---

## 👩‍💻 For Developers & Teams

- **Build once, run everywhere** — desktop, tablet, mobile browser, native iOS, native Android
- **Modular** — package any new functionality as a plugin, install and re-use across projects, sell on the marketplace
- **Streams abstraction** — just like Unix lets you work with files, Qbix lets you work with streams. Real-time updates, subscriptions, notifications, and access control come for free
- **Scalable by design** — automatic DB sharding, smooth scale-up while staying online
- **Efficient** — minimizes server round-trips, caching at all layers kept fresh by socket.io
- **Flexible** — override almost anything, import from Zend or other frameworks without conflicts
- **Built for teams** — per-developer local config, shared installer tracking versions and migrations per plugin

Support, certification, and training available from Qbix, Inc.

🔗 [Learn more](https://qbix.com/platform/welcome/developer) · [Developer Guide](https://qbix.com/platform/guide) · [Video Tutorials](https://qbix.com/platform/tutorials) · [Community Forum](https://community.qbix.com/)

---

## 🎨 For Designers

- **Separation of concerns** — designers work on themes without touching application logic; developers work on logic without touching themes
- **Multiple targets** — themes work across desktop, tablet, and mobile orientations and touch events out of the box
- **Dynamic interfaces** — virtual pages that load dynamically while correctly handling browser history and the back button, using HTML5
- **Reusable building blocks** — self-contained tools that anyone can place on pages
- **Live front-end scripting** — with basic JavaScript, listen to socket.io stream messages for real-time UI updates
- **Theme marketplace** — package and sell polished themes; every app using your theme gives your brand exposure

🔗 [Learn more](https://qbix.com/platform/welcome/designer)

---

## 📣 For Interactive Marketing Agencies

Qbix was built in part by industry veterans who spent years designing social media campaigns and Facebook apps. Quick turnaround, flexibility, and reliability are baked in:

- **Separation of concerns** — designers create themes first; developers wire up back-end support when the project kicks off; sysadmins and testers operate in a common structure
- **Reusable building blocks** — demos can be thrown together quickly; earlier projects accelerate later ones
- **Flexible and interoperable** — back-end and front-end APIs designed to play nicely with everything
- **Viral mechanics built in** — one-step invite system, engagement tracking, virality metrics
- **Scales on viral days** — DB layer designed for smooth scale-up without downtime

🔗 [Learn more](https://qbix.com/platform/welcome/agency)

---

## 🛠 Technology Stack

**Back End**
- **PHP** — runs on any environment with PHP 5+
- **MySQL** — primary data store (additional adapters in progress)
- **Node.js** — optional but recommended; enables real-time updates, notifications, and socket.io

**Front End**
- **Browsers** — efficient web app libraries for desktop and mobile browsers
- **Cordova / PhoneGap** — native iOS and Android apps with phone contact list integration
- **jQuery** — used by select plugins on the front end
- **Socket.io** — real-time UI updates, connected to Node.js on the back end

**Tested across platforms** via BrowserStack — desktops, laptops, tablets, and mobile phones, web and native.

🔗 [Full stack details](https://qbix.com/platform/welcome/stack)

---

## 📸 Screenshots & Videos

**Platform screenshots:**

![Desktop](https://qbix.com/screenshots/desktop.png)
![Conversations](https://qbix.com/screenshots/conversations.png)
![Personal](https://qbix.com/screenshots/personal.png)
![Profiles](https://qbix.com/screenshots/profiles.png)

**Feature demos** (click to watch):

| Chat | Videoconferencing | Events | Rides |
|---|---|---|---|
| [![Chat](https://img.youtube.com/vi/QJg3ZwKalmU/3.jpg)](https://www.youtube.com/watch?v=QJg3ZwKalmU) | [![Videoconferencing](https://img.youtube.com/vi/opeLeOStuPU/3.jpg)](https://www.youtube.com/watch?v=opeLeOStuPU) | [![Events](https://img.youtube.com/vi/RTFcFGZeCsw/3.jpg)](https://www.youtube.com/watch?v=RTFcFGZeCsw) | [![Rides](https://img.youtube.com/vi/Z7Q7IzVv1VU/3.jpg)](https://www.youtube.com/watch?v=Z7Q7IzVv1VU) |

| People | Payments | Notifications | Edit HTML |
|---|---|---|---|
| [![People](https://img.youtube.com/vi/ZRfOKuacdqI/3.jpg)](https://www.youtube.com/watch?v=ZRfOKuacdqI) | [![Payments](https://img.youtube.com/vi/g9VV1eEbDww/3.jpg)](https://www.youtube.com/watch?v=g9VV1eEbDww) | [![Notifications](https://img.youtube.com/vi/rtf7e0lAg8w/3.jpg)](https://www.youtube.com/watch?v=rtf7e0lAg8w) | [![Edit HTML](https://img.youtube.com/vi/-DgaTwG1csc/3.jpg)](https://www.youtube.com/watch?v=-DgaTwG1csc) |

**The vision for Social AI in communities:**

[![Social Media](https://img.youtube.com/vi/72GgWzIzYjM/3.jpg)](https://www.youtube.com/watch?v=72GgWzIzYjM)
[![Why for Communities](https://img.youtube.com/vi/d-aVMmY7BmE/3.jpg)](https://www.youtube.com/watch?v=d-aVMmY7BmE)
[![Why for People](https://img.youtube.com/vi/Je_quk1FtBw/3.jpg)](https://www.youtube.com/watch?v=Je_quk1FtBw)

**3-Minute Showcase — one app you can build with Qbix:**

[![Showcase](https://qbix.com/img/thumbnails/showcase.png)](https://vimeo.com/208438090)

---

## 🚀 Get Started

- **Platform Portal:** [qbix.com/platform](https://qbix.com/platform)
- **Developer Guide:** [qbix.com/platform/guide](https://qbix.com/platform/guide)
- **Video Tutorials:** [qbix.com/platform/tutorials](https://qbix.com/platform/tutorials)
- **Token Economics:** [QBUX Whitepaper](https://qbix.com/QBUX/whitepaper.html#ECONOMICS)
- **Community Forum:** [community.qbix.com](https://community.qbix.com/)
- **Press:**
  - [LA Weekly: Restoring Healthy Communities](https://www.laweekly.com/restoring-healthy-communities/)
  - [Disrupt Magazine: Decentralizing Social Media](https://disruptmagazine.com/decentralizing-social-media-platforms_by-and-for-the-people/)

---

*Qbix is the social infrastructure layer underlying [Intercoin](https://intercoin.org) — blockchain applications for communities. All platform code is AGPL-3.0 licensed.*
