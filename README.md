# Hi, I'm Uğur Mert Çavuşoğlu

Computer Engineering student at İzmir Institute of Technology. I work on on-device machine learning and build products end to end: model, backend, mobile client and deployment.

## Work

**Machine Learning Engineer at HubX** (since July 2026). On-device machine learning: models that run entirely on the phone, in real time and without a server.

## Projects

### [İYTE Mobile](https://iytemobil.com)

A campus app for İzmir Institute of Technology students, built and run solo: mobile app, API, admin panel, scrapers, website and infrastructure. Live on the [App Store](https://apps.apple.com/tr/app/i-yte-mobile/id6761460550) and [Google Play](https://play.google.com/store/apps/details?id=com.iytemobil.app).

- **Mobile:** React Native and Expo. Social feed, real-time chat, clubs and events, carpooling, bus schedules, cafeteria menus, push notifications.
- **Backend:** NestJS, PostgreSQL (Prisma), MongoDB for chat, Redis, Socket.IO.
- **Infrastructure:** Docker on Ubuntu, Nginx with rate limiting, Suricata IDS and Wazuh SIEM.
- **Also:** React admin panel, Python scrapers and a [Next.js website](https://github.com/ugurcavusoglu/iytemobil_website).

### [Quixes](https://quixes.com)

Know what to fix before you merge. Quixes reviews pull requests, tests the app with AI personas on your own computer and brings the results into the team's workspace: organizations, teams and projects connected to GitHub. TypeScript and Node. Try it on the [playground repo](https://github.com/ugurcavusoglu/quixes-playground).

### UX-Lab (private)

The usability lab behind Quixes. AI agents play realistic personas on real iOS and Android simulators and in browsers, use the product's flows like a first-time user, and judge what they see against a catalog of more than 250 HCI principles (WCAG 2.2, Nielsen, Shneiderman, Apple and Android guidelines). Every finding is verified with screenshots, accessibility data or code references before it reaches the report, and confirmed findings become regression tests. It also simulates how different user segments would receive a change.

### Sinyal (private)

A social media studio that runs on a laptop. From a product's repository or website it extracts the brand, captures screens and recordings, writes post ideas, renders videos and visuals, plans a calendar and publishes to Instagram, Facebook, TikTok, X and YouTube. Results that are entered back teach the weekly plan which features and formats work.

### Social Lab (private)

Social listening for any product: finds public conversations about the problem a product solves on YouTube and Turkish sites, masks personal data, and drafts transparent reply suggestions for a social media team. It also collects the features people ask for. Now part of Sinyal as its listening screen.

### An AI software company (private)

A multi-agent delivery system on Claude Code: issues are triaged, planned, implemented, tested, reviewed and merged through GitHub with fixed merge gates. Quixes, UX-Lab and Sinyal are built with it.

## Research

- [**Reward granularity in RLVR, re-measured**](https://github.com/ugurcavusoglu/reward-granularity-reproduction): we re-evaluated the five public GRPO checkpoints of a 2026 paper on GSM8K. The paper's 10-point lead for process reward did not reproduce; outcome reward scored highest. Includes a Turkish GRPO extension.
- [**Alignment via DPO**](https://github.com/ugurcavusoglu/Alignment-via-DPO): TinyLlama-1.1B aligned with SFT and DPO using LoRA on HH-RLHF.
- [**NLP model benchmark**](https://github.com/ugurcavusoglu/NLP_Midterm): classical, recurrent and transformer models compared on five NLP tasks.

## What I work on

- **On-device ML:** knowledge distillation, quantization and LoRA fine-tuning; shipping models with Core ML and on mobile NPUs; measuring latency and memory on real devices.
- **Computer vision:** segmentation, detection and tracking with PyTorch and OpenCV.
- **Language models:** SFT, DPO and GRPO training, evaluation and reproducing published results.
- **AI agents:** multi-agent systems on Claude Code and MCP, with tests and review gates for what agents produce.
- **Mobile:** Swift and Metal, Kotlin, React Native and Expo, Flutter.
- **Backend and infrastructure:** NestJS, FastAPI, PostgreSQL, MongoDB, Redis, Docker, Nginx, Linux server hardening and security monitoring.

---

[Email](mailto:cavusogluugurmert@gmail.com) · [LinkedIn](https://linkedin.com/in/ugurmertcavusoglu)
