<p align="center">
  <img src="./assets/terminal.svg" alt="weebernom@kali terminal: whoami, projects and Nightcrawler status" width="100%">
</p>

### Momin

Cybersecurity student at GIKI (BS '29). Former AI/LLM Team Lead intern at QuantumLogics.

I build things and then try to break them. Right now that means an LLM-driven pentesting agent, a homelab that doesn't trust its own network, and whatever firmware I can flash onto an ESP32 that weekend.

---

## 🌟 Currently Building

- 🕷️ **Nightcrawler**: LLM-driven pentesting agent. A Kali MCP server on a rooted Android phone runs the tools; llama-server on my homelab runs the model. Tailscale links the two, so neither device faces the public internet.
- 🏠 **Homelab**: headless Debian 13 server on a broken-screen laptop. Docker stack with Jellyfin, Pi-hole, Ollama + Open WebUI, Uptime Kuma and a Samba NAS, gated behind Tailscale with UFW rules around Docker.
- 🧰 **[tools.momibat.me](https://tools.momibat.me)**: 45+ client-side browser utilities, built with a small team of friends in plain HTML/CSS/JS, deployed on Cloudflare Pages with HSTS and security headers.

## ✅ Shipped

- 🤖 **[DLS Mentor](https://github.com/weebernom/Dls-AI-Chatbot)**: RAG teaching assistant for Digital Logic Studio, built as team lead at QuantumLogics. Node.js/Express on Groq's llama-3.3-70b, Pinecone + LangChain.js retrieval, MongoDB session memory, JWT auth, rate limiting, audited end-to-end for prompt injection.
- 📸 **[ig-quote-bot](https://github.com/weebernom/ig-quote-bot)**: Playwright scrapes Reddit, Gemini curates and captions, Pillow renders, Meta Graph API posts.
- 💬 **[PersonalAI](https://github.com/weebernom/PersonalAI)**: discord.js bot with slash commands, running gemma2:2b and llama3.2:3b locally through Ollama.
- 🖥️ **SSH portfolio**: Go + Wish/Bubble Tea/Lip Gloss. Try `ssh momibat.me`.
- 📡 **[bruce-esp32-devkitv1-headless](https://github.com/weebernom/bruce-esp32-devkitv1-headless)**: Bruce firmware on a bare ESP32 DevKit, no screen or buttons. Added a headless board target and serial commands for Wi-Fi/BLE recon and timed attacks, plus a Python panel that drives it over USB so it never drops mid-attack. Squeezed it into 4MB by resizing partitions and taming an LTO link that ran out of memory.
- 🗂️ **[Student Record Management System](https://github.com/weebernom/student-record-management-system)**: C++/wxWidgets desktop app for my DSA course, with a linked list, in-place merge sort and a hash table written from scratch.
- 🐬 **Hardware recon**: ESP32 Marauder on a DOIT DevKit V1, paired with a Flipper Zero over GPIO.

## 🚩 CTFs

- 🏟️ **Zero Day Arena 2026** (NeXus, GIKI · Nov 2026): organizer, not player. As Sub-Head of the CTF and Cyber Treasure Hunt team I designed four web vulnerability challenges, reworked three crypto challenges, and ran the floor for GIKI's first self-hosted CTF. About 80 participants from 11 universities.
- BreachLab Ghost track, levels 6–22
- SPLINTER, EVIL EYE, Digiinn360 Cyber Range
- SUID privesc, ret2system, process forensics, DNS exfiltration, ICMP payload extraction

## 🎓 Certifications

Cybrixen Certified Cyber Ready (CCCR) · Google Foundations of Cybersecurity · LearnQuest Linux Fundamentals · UC Davis SQL for Data Science

---

## 📊 GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=weebernom&show_icons=true&include_all_commits=true&custom_title=root%40weebernom%3A~%23%20stats&bg_color=050a06&title_color=00ff41&text_color=b6ffc4&icon_color=00ff41&ring_color=00ff41&border_color=1f5f2e&border_radius=8" alt="GitHub stats" height="170">
  <img src="https://streak-stats.demolab.com?user=weebernom&background=050a06&border=1f5f2e&stroke=1f5f2e&ring=00ff41&fire=00ff41&currStreakNum=00ff41&sideNums=00ff41&currStreakLabel=b6ffc4&sideLabels=b6ffc4&dates=4d8f5a&border_radius=8" alt="Contribution streak" height="170">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/weebernom/weebernom/output/snake.svg" alt="Contribution snake" width="100%">
</p>

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-050a06?style=flat-square&logo=python&logoColor=00ff41&labelColor=050a06)
![C++](https://img.shields.io/badge/C++-050a06?style=flat-square&logo=c%2B%2B&logoColor=00ff41&labelColor=050a06)
![Go](https://img.shields.io/badge/Go-050a06?style=flat-square&logo=go&logoColor=00ff41&labelColor=050a06)
![JavaScript](https://img.shields.io/badge/JavaScript-050a06?style=flat-square&logo=javascript&logoColor=00ff41&labelColor=050a06)
![Node.js](https://img.shields.io/badge/Node.js-050a06?style=flat-square&logo=node.js&logoColor=00ff41&labelColor=050a06)
![Express](https://img.shields.io/badge/Express-050a06?style=flat-square&logo=express&logoColor=00ff41&labelColor=050a06)
![SQL](https://img.shields.io/badge/SQL-050a06?style=flat-square&logo=mysql&logoColor=00ff41&labelColor=050a06)
![MongoDB](https://img.shields.io/badge/MongoDB-050a06?style=flat-square&logo=mongodb&logoColor=00ff41&labelColor=050a06)
![LangChain](https://img.shields.io/badge/LangChain-050a06?style=flat-square&logo=langchain&logoColor=00ff41&labelColor=050a06)
![Ollama](https://img.shields.io/badge/Ollama-050a06?style=flat-square&logo=ollama&logoColor=00ff41&labelColor=050a06)
![Docker](https://img.shields.io/badge/Docker-050a06?style=flat-square&logo=docker&logoColor=00ff41&labelColor=050a06)
![Tailscale](https://img.shields.io/badge/Tailscale-050a06?style=flat-square&logo=tailscale&logoColor=00ff41&labelColor=050a06)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-050a06?style=flat-square&logo=kalilinux&logoColor=00ff41&labelColor=050a06)
![Nmap](https://img.shields.io/badge/Nmap-050a06?style=flat-square&labelColor=050a06&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDBmZjQxIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCI%2BPHBhdGggZD0iTTEuNSAxMlM1LjUgNC41IDEyIDQuNSAyMi41IDEyIDIyLjUgMTIgMTguNSAxOS41IDEyIDE5LjUgMS41IDEyIDEuNSAxMnoiLz48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIzLjUiLz48cGF0aCBkPSJNMTIgMTJsNS01Ii8%2BPC9zdmc%2BCg%3D%3D)
![Wireshark](https://img.shields.io/badge/Wireshark-050a06?style=flat-square&logo=wireshark&logoColor=00ff41&labelColor=050a06)
![Metasploit](https://img.shields.io/badge/Metasploit-050a06?style=flat-square&logo=metasploit&logoColor=00ff41&labelColor=050a06)
![Git](https://img.shields.io/badge/Git-050a06?style=flat-square&logo=git&logoColor=00ff41&labelColor=050a06)

---

## 🔗 Links

📩 **DM me to talk security, LLM agents, or homelabs.**

[![Portfolio](https://img.shields.io/badge/Portfolio-momibat.me-050a06?style=flat-square&labelColor=050a06&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzAwZmY0MSIgZD0iTTEyIDEuNWMtNC4zIDAtNyAzLjMtNyA3LjZ2My40YzAgMS4xLS42IDIuMi0xLjUgMi45TDIgMTYuNWgyMGwtMS41LTEuMWMtLjktLjctMS41LTEuOC0xLjUtMi45VjkuMWMwLTQuMy0yLjctNy42LTctNy42eiIvPjxwYXRoIGZpbGw9IiMwNTBhMDYiIGQ9Ik0xMiA1LjJjLTIuNiAwLTQuMiAyLTQuMiA0LjYgMCAyLjcgMS44IDQuOSA0LjIgNC45czQuMi0yLjIgNC4yLTQuOWMwLTIuNi0xLjYtNC42LTQuMi00LjZ6Ii8%2BPHJlY3QgeD0iOS4zIiB5PSI5IiB3aWR0aD0iMiIgaGVpZ2h0PSIxLjMiIHJ4PSIuNCIgZmlsbD0iIzAwZmY0MSIvPjxyZWN0IHg9IjEyLjciIHk9IjkiIHdpZHRoPSIyIiBoZWlnaHQ9IjEuMyIgcng9Ii40IiBmaWxsPSIjMDBmZjQxIi8%2BPHBhdGggZmlsbD0iIzAwZmY0MSIgZD0iTTUgMTcuNWgxNGwxLjYgNC41SDMuNHoiLz48cmVjdCB4PSIxMC44IiB5PSIxOSIgd2lkdGg9IjIuNCIgaGVpZ2h0PSIxLjIiIHJ4PSIuMyIgZmlsbD0iIzA1MGEwNiIvPjwvc3ZnPgo%3D)](https://momibat.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-momibat-050a06?style=flat-square&labelColor=050a06&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzAwZmY0MSIgZD0iTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDItMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM1VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1MCAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzMHpNNy4xMiAyMC40NUgzLjU2VjloMy41NnYxMS40NXpNMjIuMjIgMEgxLjc3Qy43OSAwIDAgLjc3IDAgMS43M3YyMC41NEMwIDIzLjIzLjc5IDI0IDEuNzcgMjRoMjAuNDVjLjk4IDAgMS43OC0uNzcgMS43OC0xLjczVjEuNzNDMjQgLjc3IDIzLjIgMCAyMi4yMiAweiIvPjwvc3ZnPgo%3D)](https://www.linkedin.com/in/momibat)
[![Email](https://img.shields.io/badge/Email-Contact-050a06?style=flat-square&logo=gmail&logoColor=00ff41&labelColor=050a06)](mailto:u2025581@giki.edu.pk)
