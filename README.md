<h1 align="center">Hi 👋, I'm Nicolas Audibert</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=0E75B6&center=true&vCenter=true&width=600&lines=Software+developer;From+x86-64+assembly+to+full-stack+web;Chess+engines%2C+raytracers%2C+3D+reconstruction;Cybersecurity+%26+digital+forensics+enthusiast" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://ttg-phyros.github.io"><img src="https://img.shields.io/badge/Portfolio-0E75B6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/nicodibert"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.youtube.com/@nicolasaudibert2974"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="mailto:nicodibert@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=ttg-phyros&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="Profile views" />
</p>

## 🧑‍💻 About me

I'm a developer who likes understanding things **all the way down**: I've written a libc in assembly, a raytracer and a chess engine from scratch, and I ship production-ready web apps with Docker, queues and OAuth.

- 🔧 **Systems & performance**: C, C++, Rust, x86-64 assembly, bitboards, SIMD (AVX2)
- 🧠 **AI / ML**: NNUE training through self-play, multi-view 3D reconstruction, TensorFlow
- 🌐 **Full-stack**: Next.js, React, TypeScript, Node.js, Prisma, Redis/BullMQ, PostgreSQL/MySQL
- 🛡️ **Security**: TryHackMe, Kali, Nmap; currently learning **Autopsy** and **Volatility** (digital forensics)
- ⚡ Fun fact: I used my first PC at age 3

## 🚀 Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| 🏆 [**ClawBot**](https://github.com/TTG-Phyros/hackathon-code4sud-2026) | **Winner of the Code4Sud × Oreus AI hackathon** (Marseille, December 2026, team project). An AI agent that drives an SO-101 robotic arm from a single sentence in French: it observes, plans, acts, checks its own work and asks when in doubt. 180/180 successful runs in simulation, 395 automated tests | Python · FastAPI · OpenCV · React · Docker |
| 🦀 [**Rust Chessbot**](https://github.com/TTG-Phyros/Rust-Chessbot) | Chess engine that learns by playing itself: bitboards, PVS alpha-beta, incremental **NNUE** evaluation (AVX2), UCI-compatible. GPU self-play training with automatic CPU fallback, plus a web UI to play, analyse and drive training | Rust · burn · React · Docker |
| ⌚ [**tg-rust**](https://github.com/TTG-Phyros/tg-rust) | Timegrapher for mechanical watches that only needs a microphone: rate, beat error and amplitude, explained in plain words with a diagnosis. Rust port of [tg](https://github.com/vacaboja/tg) by Marcello Mamino, adding sound-card calibration over NTP, a first-use assistant, six-position tests, watch records with PDF reports, and a light/dark desktop UI. 290+ automated tests | Rust · egui · DSP |
| 📐 [**Snap2CAD**](https://github.com/TTG-Phyros/Snap2CAD) | Photograph a real-world part, get a dimensionally accurate, editable CAD model: feed-forward multi-view reconstruction + primitive fitting, exported as parametric B-rep/STEP | Python · Computer vision · CAD |
| 🎬 [**ShareFin**](https://github.com/TTG-Phyros/ShareFin) | Jellyfin plugin to share a movie, series, season or episode through a password-protected, revocable link. No account needed for the recipient: the plugin serves its own page, player and media endpoints | C# · .NET 10 · JavaScript |
| ♟️ [**ChessBot**](https://github.com/TTG-Phyros/ChessBot) | Chess engine in C (full legal move generation, minimax) with a C API proxy and bot adapter (libmicrohttpd, libcurl, json-c), a React web UI and a CLI mode | C · React |
| 📣 [**SocialDeck**](https://github.com/TTG-Phyros/SocialDeck) | Publish to LinkedIn, Instagram, Facebook, Threads, Pinterest, YouTube and Google Business in one click: OAuth2, scheduled publishing, media upload, dashboard | Next.js · Prisma · MySQL · Redis/BullMQ · Docker |
| 🖥️ [**PcPartLister**](https://github.com/TTG-Phyros/PcPartLister) | Stock management for used PC parts, PC configurator and profitability tracking for a build-and-resell business, with role-based auth and idempotent migrations | Next.js · TypeScript · PostgreSQL · Docker |
| 💡 [**Raytracer**](https://github.com/TTG-Phyros/Raytracer) | Raytracing engine with reflections, dynamic shadows and configurable scenes (spheres, planes, cubes) | C++ |
| 🕹️ [**Arcade**](https://github.com/TTG-Phyros/Arcade) | Game platform with dynamically loaded games and graphics libraries (NCurses, SDL2, SFML) and a score system | C++ |
| ⚙️ [**miniLibC**](https://github.com/TTG-Phyros/mibiLibC) | Re-implementation of C standard library functions (`memcpy`, `memmove`, `strlen`, `strstr`...) in assembly | x86-64 ASM |
| 🐚 [**Zsh functions for THM**](https://github.com/TTG-Phyros/Zsh-functions-for-THM) | Shell helpers for TryHackMe: VPN fixes, target setup and quality-of-life shortcuts | Zsh |

More: [Trade](https://github.com/TTG-Phyros/Trade) (crypto trading bot, Python) · [Survivor](https://github.com/TTG-Phyros/Survivor) (coaching dashboard, TypeScript) · [myRPG](https://github.com/TTG-Phyros/myRPG) · [myRadar](https://github.com/TTG-Phyros/myRadar) · [myNavy](https://github.com/TTG-Phyros/myNavy) · [myHunter](https://github.com/TTG-Phyros/myHunter) (C)

## 🛠️ Tech stack

**Languages**

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![Assembly](https://img.shields.io/badge/assembly-%23525252.svg?style=for-the-badge&logo=assemblyscript&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
![Haskell](https://img.shields.io/badge/Haskell-5e5086?style=for-the-badge&logo=haskell&logoColor=white)
![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Markdown](https://img.shields.io/badge/markdown-%23000000.svg?style=for-the-badge&logo=markdown&logoColor=white)

**Frontend & backend**

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Next.js](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![.NET](https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34)

**DevOps & tools**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/apache-%23D42029.svg?style=for-the-badge&logo=apache&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)

**AI / data**

![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

**Security**

![Kali Linux](https://img.shields.io/badge/kalilinux-%23557C94.svg?style=for-the-badge&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/nmap-4B75BA?style=for-the-badge&logo=nmap&logoColor=white)
![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)

**Hardware & design**

![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-Raspberry_Pi-C51A4A?style=for-the-badge&logo=Raspberry-Pi)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-%2300C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)
![Photoshop](https://img.shields.io/badge/photoshop-%23001e36.svg?style=for-the-badge&logo=photoshop&logoColor=31a8ff)
