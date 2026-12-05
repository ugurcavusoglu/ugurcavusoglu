# Hi, I'm Uğur Mert Çavuşoğlu

Computer Engineering student at İzmir Institute of Technology. I work on on-device machine learning and build products end to end: model, backend, mobile client and deployment.

**Machine Learning Engineer at HubX** (since July 2026): on-device machine learning, models that run entirely on the phone, in real time and without a server.

## [Quixes](https://quixes.com): know what to fix before you merge

Code review looks at the code; whether a screen still makes sense to a first-time user usually comes out after release. Quixes gives every change both looks before it ships: it reviews the pull request and tests the running app with AI personas, then brings the results into the team's workspace.

- **Findings have to survive.** Deterministic tools run first (gitleaks, osv-scanner, ESLint), an agent reviews the change against the team's rules and the language's own, and a separate agent tries to disprove every finding. Each finding that stays names the file, the line, the rule it breaks and a suggested fix.
- **Accuracy is measured, not claimed.** A labelled set of changes with planted problems and clean decoys gives the reviewer's precision and recall.
- **Real usability tests.** Personas use the app on real iOS and Android simulators and in browsers and report what blocked them, with screenshots and the principle each finding breaks (WCAG 2.2, Nielsen, Apple and Android guidelines).
- **Your code stays with you.** Reviews and persona tests run on your own machine with your own Claude login. The hosted workspace keeps organizations, teams and projects, signed in with GitHub.
- **Built with** TypeScript and Node, zero-dependency scripts for the lab, Playwright and mobile-mcp for device sessions.

Try it on the [playground repo](https://github.com/ugurcavusoglu/quixes-playground).

## [İYTE Mobile](https://iytemobil.com): campus life in one app

İYTE Mobile brings what İzmir Institute of Technology students check every day into one app and adds a social layer on top: feed, real-time chat, clubs and events, carpooling, live buses, cafeteria and dorm menus, restaurants and push notifications. I designed, built and run it alone, and it is live on the [App Store](https://apps.apple.com/tr/app/i-yte-mobile/id6761460550) and [Google Play](https://play.google.com/store/apps/details?id=com.iytemobil.app).

- **Backend:** NestJS with 547 REST endpoints in 49 modules, PostgreSQL through Prisma (88 models), MongoDB for chat, Redis, Socket.IO for real time, and 205 test files.
- **Mobile:** React Native and Expo, 82 screens in Turkish and English, push notifications through Expo.
- **Data:** Python scrapers keep bus, minibus and dolmuş timetables, school and dorm menus and restaurants up to date.
- **Queues:** BullMQ on Redis for background jobs.
- **Infrastructure:** Docker on a self-managed Ubuntu server, Nginx with rate limiting, Suricata IDS and Wazuh SIEM.
- **Also:** a React admin panel and a [Next.js website](https://github.com/ugurcavusoglu/iytemobil_website).

Numbers as of November 2026.

## Also building (private)

- **UX-Lab:** the usability lab behind Quixes. AI agents play realistic personas on real simulators and browsers, judge what they see against more than 250 HCI principles, verify every finding with evidence and turn confirmed findings into regression tests.
- **Sinyal:** a social media studio that extracts a product's brand from its repository or website, writes post ideas, renders videos and visuals, plans a calendar and publishes to Instagram, Facebook, TikTok, X and YouTube.
- **Social Lab:** social listening for any product. It finds public conversations about the problem a product solves, masks personal data and drafts transparent reply suggestions for a social media team. Now Sinyal's listening screen.
- **An AI software company:** a multi-agent delivery system on Claude Code that triages, plans, implements, tests, reviews and merges work through GitHub with fixed merge gates. Quixes, UX-Lab and Sinyal are built with it.

## What I work on

- **On-device ML:** knowledge distillation, quantization and LoRA fine-tuning; shipping models with Core ML and on mobile NPUs; measuring latency and memory on real devices.
- **Computer vision:** segmentation, detection and tracking with PyTorch and OpenCV.
- **Language models:** SFT, DPO and GRPO training and evaluation.
- **AI agents:** multi-agent systems on Claude Code and MCP, with tests and review gates for what agents produce.
- **Mobile:** Swift and Metal, Kotlin, React Native and Expo, Flutter.
- **Backend and infrastructure:** NestJS, FastAPI, PostgreSQL, MongoDB, Redis, Docker, Nginx, Linux server hardening and security monitoring.

---

[Email](mailto:cavusogluugurmert@gmail.com) · [LinkedIn](https://linkedin.com/in/ugurmertcavusoglu)
