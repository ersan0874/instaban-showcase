<h1 align="center">Instaban</h1>

<p align="center"><b>Your company's Instagram, run by a whole team — not one phone and one person. Scheduling, DMs, comments and stats in one Persian panel.</b></p>

<p align="center"><a href="README.md">فارسی</a> · <b>English</b></p>

<p align="center">
  <img alt="Status: enterprise, per-company contract" src="https://img.shields.io/badge/status-enterprise%20%C2%B7%20private%20deployment-purple">
  <img alt="Instagram" src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white">
  <img alt="By Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

<p align="center"><img alt="Instaban logo" src="assets/logo.png" width="110"></p>

![Instaban publishing queue](assets/dashboard.jpg)

Instaban is an enterprise Instagram management tool for businesses: prepare and schedule content in advance, answer customer DMs and comments from inside the panel, and see the stats of every post. Unlike shared subscription tools, Instaban is deployed separately and privately for each company; your account and data stay in your own hands.

Built by [Toraj Mohseni](https://torajmohseni.ir) — I design and develop it, and it is delivered per company under a separate contract.

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [Gallery](#gallery)
- [Architecture and technology](#architecture-and-technology)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Order it for your company](#order-it-for-your-company)

## The problem

- Publishing depends on one person's memory and time; the day they are away, the page is silent.
- Customer DMs and comments get lost between several phones and people, and replies arrive late.
- Post stats are scattered; nobody knows which content actually brought customers.
- Foreign subscription tools keep your company's account and data on someone else's server.

## How it works

1. **Content is prepared and scheduled** — posts, reels, stories and carousels with covers and captions are arranged in advance and published on time.

2. **The customer writes** — DMs and comments appear inside the panel and the team replies from there; the conversation history stays.

3. **Stats are read** — views, engagement and the result of each post are in the panel, so the next content is built on numbers, not guesses.

## Features

| Feature | What it gives you |
|---|---|
| Scheduling posts, reels, stories and carousels | The page publishes on time by itself; the content team plans the whole week in one place |
| Reel covers and pre-publish preview | What you see is what gets published |
| DMs and comments managed inside the panel | Customer replies don't get lost, and the manager sees who answered |
| Saved replies and ice breakers | Repeated questions get fast, consistent answers |
| Stats for every post and page | You know which content brought customers and which did not |
| Multiple pages and users with separate access | Each brand and teammate sees only what they should |
| Persian RTL interface, on phone and web | An Iranian team works with it without long training |
| Private deployment for your company | Your account and data stay with you, not on a shared subscription server |

## Gallery

> Screenshots use demo data.

![Publishing queue: scheduled posts and reels, day by day](assets/dashboard.jpg)

*Publishing queue: scheduled posts and reels, day by day*

![Scheduling a post: caption and publish time (Tehran time)](assets/main.jpg)

*Scheduling a post: caption and publish time (Tehran time)*

![Page stats: followers, growth, reach, engagement, best time and top post](assets/stats.jpg)

*Page stats: followers, growth, reach, engagement, best time and top post*

![Publishing queue on mobile](assets/mobile.jpg)

*Publishing queue on mobile*

## Architecture and technology

Instaban is one of the three apps in the "Ban" family, developed alongside ProjeBan and Moshtariban in one private repository. The app is built with Flutter, each company's dedicated server is set up separately, and the Instagram connection uses the official route.

```mermaid
flowchart LR
    A[Content and sales team] --> B[Your company's Instaban panel]
    B --> C[Instagram]
    C --> D[Customer]
    D --> B
```

## Status and roadmap

- **Status:** in daily use managing a real business page; development continues.
- **Next:** an offline web version for iPhone and richer stats and reporting.

## FAQ

**Is Instaban free?**
No. Instaban is an enterprise product, deployed privately for each company under a separate contract. In the "Ban" family only ProjeBan is free: [projeban-releases](https://github.com/ersan0874/projeban-releases)

**Where do our data and Instagram account stay?**
On your own company's dedicated server. There is no public subscription and no shared server.

**What gets customized for our company?**
Pages, users and access levels, saved replies and your team's workflow; the system is arranged around how you work, not a ready-made template.

**How do we start?**
Message me through my personal site so we can talk about your company and page, and agree on the contract and delivery schedule.

## Why the code is not public

Instaban is deployed privately for each company and works with that company's account and customer data; the code and data are not published. This page is a product showcase only.

## Order it for your company

If your company's Instagram page brings customers but running it hangs on one person and one phone, I will set Instaban up for your company too — under a separate contract, with private deployment.

Built by [Toraj Mohseni](https://torajmohseni.ir) — to order, message me through my personal site: [torajmohseni.ir](https://torajmohseni.ir)
