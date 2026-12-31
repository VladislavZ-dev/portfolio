---
title: "Letmecook: A Recipe Book Application"
date: 2026-11-20
type_badge: "Personal Project"
---

## A Little Bit About Me

I genuinely enjoy spending time in the kitchen and cooking new meals. But instead of learning just a couple of recipes and making them on repeat, I like exploring new dishes all the time. The downside? With so many recipes, I eventually forget how to make them. If you asked me to recreate a dish I cooked six months ago, I probably couldn't. I forget the details, and relearning it from scratch takes way too much effort. I really miss some of the meals I've made in the past, and I wanted a quick way to bring them back.

Another fact about me is that I'm always writing lists. It's a habit I picked up when I started working in cybersecurity. There are so many concepts and technologies to keep track of that my brain can only hold so much at once. Whenever I tackle a new topic, whether it's the OWASP WSTG methodology or a certification, I end up creating a giant list in Obsidian to consolidate everything I'm learning. I like to call it my second brain.

## Combining These Two Realities

Since I love cooking and making lists, the obvious idea was to just create a list of every recipe I've ever made. Still, that didn't quite feel right. Writing recipes into Obsidian felt too tedious. I treat Obsidian like work, not something I want to use when I'm hungry. Writing them in a physical notebook wasn't any better (my cursive handwriting is awful). Plus, cooking is a very visual activity: a wall of text isn't going to cut it. I wanted photos, categories, and a way to quickly search for a specific dish the moment I started craving it. Trying to organize 80 walls of text sounded like a nightmare. I needed something better.

## The Dream Come True

After thinking about it for a while, I came up with a plan: build a full-stack digital cookbook. It would store my recipes in an engaging way, complete with photos, categories, and sorting, while also doubling as a personal menu. I could just open it up, browse the dishes I've made, and pick what I want to eat that day.

In a way, I became my own stakeholder with a list of requirements. And since I was going to build it with security in mind from day one, it naturally turned into an application security project of its own.

## The Architecture of the Solution

With the main requirements sorted out, I started designing the architecture. First, I needed a **REST API** with full CRUD operations: `GET` endpoints to fetch recipes individually or in bulk, `POST` to create new ones, `PUT` to edit them, and `DELETE` to remove them. To build it, I went with **Node.js and Express**, as it's well-suited for this kind of API, and I enjoy writing JavaScript.

For the **frontend**, I stayed in the JavaScript ecosystem and chose **React**. My main goal there was usability: a clean, cozy interface that's actually pleasant to use in the kitchen. For the **database**, I went with **PostgreSQL** since I've worked with it before and it's rock-solid. To avoid introducing database-level vulnerabilities like SQL injection, I paired it with **Prisma** as the ORM for its simplicity and safe query handling.

The frontend, backend, and database are all **containerized**, making the app easy to spin up anywhere in seconds. I haven't set up a deployment pipeline yet because I haven't decided on permanent hosting. I'll tackle that once the cookbook feels more complete. Most likely, I'll host it on a device at home like a **Raspberry Pi**, at which point wiring up a pipeline that deploys over SSH will be straightforward.

The last piece of the architecture was **image storage**. Traditional databases like PostgreSQL aren't meant for storing large binary files, so I needed a separate place for all my food photos. I ended up connecting the app to **Google Drive**: it's free, gives me 15 GB of storage, and hooks right into my Google account via **OAuth 2.0** over HTTPS.

## Development With Security in Mind

I didn't just want an app that works, I wanted it to be secure. Since security is my day job, this was a great chance to put what I know into practice right from the start:

- **HTTPS Everywhere:** I configured all connections to use HTTPS only, backed by the **HSTS** header to enforce it. I even set up the necessary certificates and imported a custom CA certificate into my browser so it trusts the local app. Everything between components is encrypted in transit.
- **No Leaked Secrets on the Frontend:** During my pentesting work, I've tested plenty of real-world applications that exposed sensitive data to the frontend: things like LLM API keys or third-party access tokens that should *never* leave the server. In my app, the frontend only receives the exact data it needs to display. Database connection strings and OAuth client credentials stay strictly on the backend. Looking at the frontend alone, you wouldn't even know those external services exist.
- **Defense in Depth:** I also took care of strict **CORS** rules, server-side **rate limiting** to protect against abuse and DoS, **input sanitization** (even if I'm the only user), and **HTTP header hardening** so the server doesn't leak unnecessary details that would only help an attacker during reconnaissance.

## Some Notes About the Attack Surface

The app is still in its early stages. I'm only human, and my free time is limited (especially while I'm busy putting this portfolio together!). Because of that, the attack surface is still fairly small. The biggest missing feature right now is **authentication and authorization**. There are no user accounts yet. I'm well aware that Broken Access Control is #1 on the OWASP Top 10 and is closely tied to user accounts, so until I add multi-user support, I'm not really putting my AppSec skills to the test at their fullest potential.

## Demo

Below, you can watch a quick video showcasing how the application works:

<video controls width="100%">
  <source src="/videos/letmecook.mp4" type="video/mp4">
</video>