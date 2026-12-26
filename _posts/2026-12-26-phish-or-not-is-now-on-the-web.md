---
title: "phish-or-not is now on the web: paste a link, get a verdict"
date: 2026-12-26 13:00:00 -0300
categories: [Projects, Cybersecurity]
tags: [phishing, web, open-source]
description: "The anti-phishing link analyzer now runs in the browser: paste a suspicious link, get a 0-100 risk score with every signal explained in English or Portuguese. No install, no tracking, analyzed links are never stored."
---

The command-line version of [phish-or-not](https://github.com/0x52r/phish-or-not) had one problem: the people who most need it don't open a terminal. A suspicious link arrives on WhatsApp, and the decision — click or not — happens in seconds, on a phone.

So v0.4 is the web version: **[phish-or-not-0x52r.vercel.app](https://phish-or-not-0x52r.vercel.app)**. Paste the link, get a 0–100 risk score and every signal explained in plain language, in English or Portuguese. A fake bank link scores 95/100; the real bank site scores 0.

## Same brain, no install

The page is static and tracker-free. Analysis runs in a Python serverless function that imports the exact same heuristics module as the CLI — brand impersonation, typosquats, shortener resolution, domain age via RDAP, urgency words. One source of truth, so the web and the terminal always agree.

## The hard part wasn't the page

Accepting arbitrary URLs from the public internet is an invitation to abuse, so the interesting work was defensive:

- **Privacy** — the submitted link is analyzed, never stored and never logged. Shareable verdict links carry the analyzed URL in the `#fragment`, which browsers never send to the server, so it stays out of logs too.
- **SSRF hygiene** — redirect resolution only runs for known shorteners, with HEAD requests only, and every hop must resolve to a public IP. URLs with embedded credentials are analyzed offline; nobody's password gets replayed to a third-party server.
- **Abuse limits** — per-IP rate limiting, size caps, http/https only, security headers, and findings rendered as text, never as clickable links. The last thing a phishing checker should do is make the scam link clickable.

## Honest limits, as always

It's heuristics, not a guarantee. A low score means "no obvious signals", not "safe" — the page says so on every verdict. It doesn't inspect page content, and a convincing URL can still lead somewhere dangerous. When in doubt: don't click, open the official app yourself.

Next on the roadmap is v1.0: a browser extension and a WhatsApp/Telegram bot, so the check happens where the link arrives. Feedback and new scam patterns are welcome as [GitHub issues](https://github.com/0x52r/phish-or-not/issues). 🎣
