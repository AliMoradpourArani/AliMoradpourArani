<div align="center">

# Ali Moradpour Arani

### AI Engineering · Web Coding · Python · Game Development

**Python · TypeScript · JavaScript · React · Godot / GDScript · Computer Graphics & Design**

<a href="https://github.com/AliMoradpourArani?tab=repositories">
  <img src="https://img.shields.io/badge/Explore-Projects-2f81f7?style=for-the-badge&logo=github&logoColor=white" alt="Explore projects" />
</a>
<a href="https://hoosseinrahimi.github.io/ForgeFlow-AI/">
  <img src="https://img.shields.io/badge/Live-ForgeFlow%20AI-6f42c1?style=for-the-badge&logo=githubpages&logoColor=white" alt="ForgeFlow AI live showcase" />
</a>
<a href="https://yellowcore.aaammmmoradali-4oqgv.arvanedge.ir/">
  <img src="https://img.shields.io/badge/Play-YELLOWCORE-ffd24a?style=for-the-badge&logo=godotengine&logoColor=070b12" alt="Play YELLOWCORE live" />
</a>

</div>

<br />

## 🔥 ForgeFlow AI

**A local-first university team platform with GitHub intelligence and a governed AI project copilot** — FastAPI + React/TypeScript monolith with a reproducible SQLite bootstrap.

One shared workspace where students track activities, projects, and submissions, professors review with a 100-point rubric, and a governed multi-agent AI layer assists through **propose → approve → execute** actions: a persistent project copilot, repository RAG, diff-aware code review, log-grounded debugging, health/briefs, and 7 specialist orchestration roles.

[**▶ Live showcase**](https://hoosseinrahimi.github.io/ForgeFlow-AI/) · [**Repository**](https://github.com/HoosseinRahimi/ForgeFlow-AI-Core)

**My work in `ForgeFlow-AI-Core` — 12+ merged contributions:**

- 🧭 **Ali Workspace** — personal workspace tab with header navigation
- 🔗 **GitHub connect & sync** — per-student GitHub connect button, GitHub ID verification, and an **in-page code editor** with a collapsible Windows-style folder tree and safe project deletion
- 🌙 **Theme system** — complete dark mode across the AI workspace and all surfaces, quick Day/Night toggle, settings drawer (Light / Dark / System), and custom theme memory
- 🌐 **i18n + responsive** — full fa/de translation parity and small-screen/mobile hardening (animated hamburger menu, in-drawer theme/language menus)
- ⚙️ **Reliability & performance** — cached project scans, dropdown menus, on-demand sections, fail-closed project execution, and DB migrations applied on startup

<br />

## 👋 About me

Hi! I'm **Ali Moradpour Arani**, a Computer Science graduate, AI engineer, and platform builder who loves to **build and create**.

I hold a **bachelor's degree in Computer Science**, work heavily with **Python and TypeScript**, and build full-lifecycle systems spanning **web platforms, AI engineering, Telegram ecosystems, and Godot game development**. I care deeply about clean architecture, great design, and rock-solid execution.

> ### ⚡ Ideas, Speed & AI Agents: How I Build
>
> **Problems inspire ideas, but ideas only matter when they are alive.**
>
> I'm constantly observing real-world friction, and with every problem comes an idea for a solution. But I don't let ideas sit in a backlog or stay as theory. My core driver is **speed of execution** — I have many ideas, and I want to bring them from concept to production rapidly and see them **working and alive in the real world**.
>
> To make that happen, **I work hand-in-hand with AI agents and modern AI engineering as force multipliers**. Pairing architectural clarity with AI agents allows me to eliminate friction, iterate at blistering speed, write hardened test-driven code, and ship complex production platforms fast. **Dream fast, build with agents, see it live.**

<br />

## 🚀 What I'm building

### 🛍️ [Stars Shop Bot — Telegram Commerce & Mini App Platform](https://github.com/AliMoradpourArani/stars-shop-bot)

**A high-performance Cloudflare-native commerce ecosystem with an in-bot customer interface, Telegram Mini App storefront, dual-currency checkout (In-Bot Toman Wallet + Telegram Stars), full in-bot conversational admin panel, automated IR Market catalog mirroring, and encrypted credential delivery** — TypeScript monorepo on Workers + D1 + KV + Queues + Pages.

Engineered end-to-end for zero-paid-dependency edge execution (strictly within Cloudflare Free tier limits):
- **Dual Payment Engine (Wallet & Telegram Stars):** Atomic debit-first in-bot wallet checkout (`UPDATE ... RETURNING` prevents overdrafts) with compensating rollback safety and card-to-card receipt top-ups (50k–50M Toman, KV receipt storage, idempotent ledger). Alongside the wallet, native **Telegram Stars (XTR)** invoices allow instant in-chat payment with dynamic Toman-to-Stars rate conversion and one-tap in-bot Stars refunds.
- **Telegram Mini App Storefront ([stars-shop-miniapp.pages.dev](https://stars-shop-miniapp.pages.dev)):** A modern mobile storefront built with React and an RTL `--tg-theme-*` design system, live catalog search, category chips, and bottom-sheet wallet checkout (`POST /api/mini/buy`).
- **Comprehensive In-Bot Admin Panel (`/admin` v1 & v2):** Complete Telegram-native operations suite — payment & top-up approvals, manual chat delivery, ticket support, segmented broadcasts, and interactive conversational wizards for adding products, stocking encrypted inventory pools, category management, promo codes, card management, and user search with manual wallet adjustments.
- **Automated Supplier Catalog Mirror (IR Market):** Full mirror covering 553 products across 9 categories with dynamic markup pricing based on live TGJU exchange rates; unattended hourly catalog re-sync operated via an automated external runner (`run_sync.sh` with scoped D1 token). Multi-stage fulfillment attempts instant AES-GCM credential vault delivery, supplier buy, or manual delivery with owner alerts.
- **Customer Referral & Retention Engine:** Attribution deep links (`/start r_<id>`) with anti-loop commission rules (5% only on external top-up funds within 30 days), automated subscription renewal reminders (3d/1d/expiry), post-expiration win-back campaigns, and flexible promo code discounts.
- **Redesigned Customer Experience:** Modern 2-column blue interactive grid (`/start`), two-column category browser with full-text product search, order history, and personal user profile. Real-time Toman market rate broadcasting in Telegram groups (TGJU gold, fiat, coins, crypto).
- **Hardened Edge Architecture:** AES-GCM encrypted inventory vault (`vault.ts`), TOTP 2FA admin authentication (`totp.ts`), HTTP-only cookie sessions, versioned purchase terms, and **106 Vitest tests + 32 Python SQLite migration tests (21 migrations) green** with automated CI/CD via GitHub Actions deploying Worker, Admin Pages, and Mini App Pages.

**Stack:** TypeScript (workspaces) · Cloudflare Workers (Hono) · Cloudflare D1 (SQLite) · Cloudflare KV · Cloudflare Queues · Cloudflare Pages · Telegram Bot API & Mini App (Web App) · React 18 · Vite · Tailwind CSS (RTL / Vazirmatn) · Zod · Vitest · Python · GitHub Actions

### 🗓️ [RoutineOS — Personal Routine, Scheduling & Performance Platform](https://github.com/AliMoradpourArani/routine-os)

**A personal operating system for routines: plan → schedule → execute → score → analyze → improve** — and when reality changes, it helps you *recover* instead of forcing you to repair the whole schedule by hand.

Covers the full personal-productivity loop: email/password auth with onboarding, categories and habits (difficulty 1–5, priority 1–4, points, durations, cognitive demand), deterministic 30-day idempotent task generation across `ONE_TIME/DAILY/WEEKLY/EVERY_N_DAYS` schedules, atomic idempotent completion (`complete_task` RPC) with timing scoring and difficulty multipliers, workload intelligence with kind overload warnings, and deterministic recommendations. On top of that: an **hour-by-hour time-boxing planner** (Top-3, persistent brain dump, solid duration blocks), a **one-task execution mode** with pause/resume and resume notes, a frictionless inbox, and an **adaptive engine with per-user behavioral learning** (duration prediction, completion probability, schedule fit — no LLMs, no external APIs): realistic capacity, learned buffers, energy-aware ranking, and a recovery engine where ML proposes, deterministic constraints decide, and you confirm.

Built as a Next.js 14 + TypeScript modular monolith on Supabase (Auth + Postgres + RLS) with docs-first engineering (full program reference, architecture, database, security, deployment guides), full **en/fa i18n + RTL** including translated engine explanations, dark/light themes, mobile-first accessible shell, rate-limited hardened APIs, query/bundle performance passes — and **95/95 Vitest green**, MIT licensed.

**Stack:** TypeScript · Next.js 14 · React · Tailwind CSS · Supabase (Auth/Postgres/RLS) · Zod · React Hook Form · Recharts · date-fns · next-themes · Vitest

### ⚡ [YELLOWCORE (`هستهٔ زرد`)](https://github.com/AliMoradpourArani/YELLOWCORE)

**An arcade reactor-defense strategy game built with Godot 4.7 and shipped as a 1:1 single-file HTML5 Edge Edition — defend the central uranium core against escalating geometric swarms on desktop and mobile.**

Command an autonomous hexagonal turret at the heart of a dark obsidian arena. Every wave forces a sharp risk-reward call: spend **Charge** mid-battle across Attack, Defense, and Utility tabs, or bank it for **+10% Wave Interest**. Conquer **4 escalating 10-wave stages** and Wave-10 Bosses (Squares, flanking/evading Circles, ranged Triangles, and shielded Pentagons), draft from **7 Boss Reward Cards** (Nova Pulse, Dual Barrel, Ricochet, Core Leech, Barrel, Lens, Capacitor), trigger **click-to-detonate EMP shockwaves**, unlock **2× speed**, and climb **Endless Mode**.

**Engineered end-to-end:** 100% procedural vector art and synth audio, centralized `Balance`/`Stats` math, proportional desktop/mobile arena scaling, permanent Lv. 14 Core Workshop progression, automated visual and playthrough QA suites, and an **ArvanCloud Edge + Baserow** live global leaderboard with mutual `+50` credit referral invites.

**Stack:** Godot 4.7 · GDScript · GL Compatibility · Procedural Vector Art & Audio · HTML5 Canvas · ArvanCloud Edge · Baserow REST API

[**▶ Play Live in Browser**](https://yellowcore.aaammmmoradali-4oqgv.arvanedge.ir/) · [**🌐 Dedicated Game Page**](https://alimoradpourarani.github.io/YELLOWCORE/) · [**Repository**](https://github.com/AliMoradpourArani/YELLOWCORE)

<p align="center"><img src="https://raw.githubusercontent.com/AliMoradpourArani/YELLOWCORE/main/docs/assets/hero.png" width="720" alt="YELLOWCORE — هستهٔ زرد" /></p>

### 🌸 [Pink Circle](https://github.com/AliMoradpourArani/Pink-Circle)

**A hand-drawn top-down arena shooter built in Godot 4.4 — my university course project, and a small study in vector art, game feel, and upgrade economies.**

Play as **Pinky**, a pink blob with an absurdly small gun, and survive endless waves of cyan jelly creatures in a minimalist forest. The gun auto-targets the nearest threat, so survival is all about movement: dodge the swarm, collect cash from every kill, and spend it on damage, range, health, or the next heal. Every upgrade gets more expensive, turning each run into a push-your-luck economy.

**Designed and built end-to-end:** every character, tree, icon, bullet, and UI element is original layered SVG art; the combat model, five-upgrade cash economy, animation state machines, and Voronoi smoke shader are all implemented in GDScript.

**Stack:** Godot 4.4 · GDScript · Mobile renderer · mobile-first virtual joystick · custom `canvas_item` shader

[**Repository**](https://github.com/AliMoradpourArani/Pink-Circle)

<p align="center"><img src="https://raw.githubusercontent.com/AliMoradpourArani/Pink-Circle/main/docs/screenshot.png" width="720" alt="Pink Circle gameplay screenshot" /></p>

### 🔺 [Toxic Triangle](https://github.com/AliMoradpourArani/tripoison)

**A neon top-down survival game created for an online game jam — exported for the browser, and built around one vicious rule: your toxicity is both your weapon and your timer.**

Pilot a glowing triangle against waves of geometric enemies. Your laser hits harder as toxicity rises, poison bottles spike it, enemy contact drains it, and the meter constantly decays. Reach **zero or full** and the run ends. Clear four escalating waves, unlock the bottle, and keep the bar alive.

**Scoped and shipped under jam pressure:** two enemy archetypes, two weapons, 26 spawn points, GPU particle beams and explosions, floating damage, and a complete game-over/finish loop — with every shape, pad, bar, and particle designed by me as original SVG art.

**Stack:** Godot 4.4 · GDScript · GL Compatibility renderer · HDR 2D · Web export

[**Repository**](https://github.com/AliMoradpourArani/tripoison)

<p align="center"><img src="https://raw.githubusercontent.com/AliMoradpourArani/tripoison/main/docs/screenshot.png" width="720" alt="Toxic Triangle gameplay screenshot" /></p>

### 🎮 [Indie Game Platform](https://github.com/AliMoradpourArani/indie-game-platform)

**A modern, local-first marketplace platform for independent game developers** — connecting players, developers, and administrators.

Built as a **modular monolith** (Presentation → Application → Domain → Infrastructure) through 9 completed phases, the platform covers the whole indie-game lifecycle: role-based auth (player / developer / admin) with JWT + RBAC, a full game domain with versions, builds, and media uploads, a **submission → admin review workflow** (`DRAFT → PENDING_REVIEW → UNDER_REVIEW → APPROVED / CHANGES_REQUIRED → PUBLISHED`), public discovery (browse, genres, game & developer pages), purchases with idempotent checkout, entitlements, a personal library, and HMAC-signed controlled downloads — with storage, payments, email, and job running behind swappable interfaces.

Now with a **personalized recommendation & discovery subsystem** (merged PR [#3](https://github.com/AliMoradpourArani/indie-game-platform/pull/3)): first-time onboarding with external taste anchors, behavior tracking (views, demos, purchases, ratings) with time decay, a transparent rule-based scoring engine with a strategy port reserved for future ML, a personalized homepage feed with cold-start fallbacks, and a `You might also like` carousel — purchase claims rejected client-side, ownership always verified server-side.

Polished with **en/fa i18n + RTL**, dark/light themes, strict portals, error popups, archive/delete flows, ARIA and mobile-first accessibility, seeded showcase games with reviews and discount codes — and hardened with security reviews, rate limits, and **48/48 runnable backend tests green**.

**Stack:** TypeScript · React · Vite · Tailwind CSS · Express · Prisma · PostgreSQL · Docker · Vitest/Supertest

### 🐸 [Ninja Frog](https://github.com/AliMoradpourArani/NinjaFrog)

**A pixel platformer built with Godot 4.**

A ninja frog hero with hand-drawn **32×32 pixel art** — idle, run, and jump animations — hops through **two handcrafted tile-based levels** built for mobile-ready 2D rendering. Collect **cherries** to score points (tracked by a shared game manager with an on-screen `Points` HUD), avoid the platform gaps, and reach the **end cup** to trigger the level transition. A pixel-art main menu lets you jump straight into either level, with controls mapped for both keyboard and gamepad.

**Stack:** Godot 4.4 · GDScript · custom pixel-art sprites · tilemaps

### 👥 [Team Project](https://github.com/AliMoradpourArani/Daily-Work-Project)

**A collaborative workspace for university teams and professors — the codebase that grew into the ForgeFlow AI core.**

Per-user dashboards for daily activities, calendar history, timelines, and connected projects — built with Python (FastAPI), React + TypeScript, SQLite with Git-tracked shared data, Docker, tests, and CI.

### 🛠️ [Solo Station](https://github.com/AliMoradpourArani/solo-station)

**A personal workspace React component.**

Activity management with statuses, calendar and timeline views, a KPI dashboard, daily-log notes, file upload, and an in-browser code editor/runner — TypeScript + Vite + CSS Modules.

### 📱 [Git Blog Demo](https://github.com/AliMoradpourArani/git-blog-demo)

**My first steps into mobile development.**

An early Android app written in Java — Retrofit networking, RecyclerView lists, and a simple modular structure.

<br />

## 🧰 Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-355570?style=flat-square&logo=godotengine&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

</div>

**AI & Data:** Python · AI engineering · LLM integrations  \
**Backend:** Python · FastAPI · Express · Next.js route handlers · Prisma · REST APIs · PostgreSQL · Supabase Auth/RLS · SQLite  \
**Frontend:** React · Next.js · TypeScript · JavaScript · Vite · Tailwind CSS · CSS Modules  \
**Cloud / Bots:** Cloudflare Workers · D1 · KV · Queues · Hono · Telegram Bot API  \
**Games:** Godot · GDScript · Pixel art · Game design  \
**Mobile / Infra:** Android (Java) · Docker · GitHub Actions · Git · Linux

<br />

## 🗣️ Languages I use

<div align="center">

<kbd>🐍 Python</kbd> <kbd>🟦 TypeScript</kbd> <kbd>🟨 JavaScript</kbd> <kbd>🎮 GDScript</kbd> <kbd>☕ Java</kbd>

</div>

**Python** is the backbone of my AI and platform work — it powers the **FastAPI backend, AI project copilots, repository RAG, and debugging tooling in the ForgeFlow AI core**, as well as my university team-project build. It sits alongside **TypeScript / JavaScript (React, Node)**, **GDScript** (Godot games), and **Java** (Android).

<div align="center">

![Top Languages by Repo](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=AliMoradpourArani&theme=github_dark)
![Top Languages by Commit](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=AliMoradpourArani&theme=github_dark)

</div>

> The charts above mirror GitHub's own language attribution, which under-reports Python for my account: commits are grouped by each repository's single primary language — `ForgeFlow-AI-Core` is classified as **TypeScript** by GitHub even though it contains a large FastAPI/Python backend — and commits pushed to **forks** (like my team-project fork) are not counted. That's why Python rules my actual work but is invisible in the GitHub-generated charts.

<br />

## 📈 Activity & commit history

<div align="center">

![Commit history](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AliMoradpourArani&theme=github_dark)

![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AliMoradpourArani&theme=github_dark)

![GitHub streak](https://streak-stats.demolab.com/?user=AliMoradpourArani&theme=github-dark)

</div>

<br />

## 📍 Find me on GitHub

<div align="center">

[![Profile](https://img.shields.io/badge/GitHub-AliMoradpourArani-181717?style=for-the-badge&logo=github)](https://github.com/AliMoradpourArani)
[![Repositories](https://img.shields.io/badge/Public-Repositories-2f81f7?style=for-the-badge&logo=github)](https://github.com/AliMoradpourArani?tab=repositories)

<br />

<sub>Build → test → break → debug → improve → repeat.</sub>

</div>