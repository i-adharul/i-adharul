# Muhammad Adharul Imron

**Full Stack Developer** · Jakarta, Indonesia

Full Stack Developer (JavaScript/TypeScript, Node.js, React, Next.js, PostgreSQL) with 3+ years in data and product at Mekari, Moladin, Paper.id, and Ruangguru. Hacktiv8 Honor Award graduate (98/100) who scored 94–100 on all 11 live-coding exams without AI. Builds tested, deployed apps anyone can try in one click: a race-safe inventory system, a realtime market dashboard, and an AI stock assistant. Seeking a full stack or backend developer role.

**Portfolio:** [adharul.my.id](https://www.adharul.my.id), with projects and CV in one place.

## Live projects

### Simpul Stok Mini: inventory where stock never goes below zero

Live: [stok.adharul.my.id](https://stok.adharul.my.id) · Code: [github.com/i-adharul/simpul-stok-mini](https://github.com/i-adharul/simpul-stok-mini)

![Simpul Stok Mini products page](images/simpul-stok-mini.png)

- Each stock change runs in one database transaction with row locking, backed by a database check constraint, so two users taking the last items at once cannot push stock below zero.
- Admin and Staff permissions on the server and in the UI, covered by Jest/Supertest tests on every pull request (GitHub Actions).
- Express, Sequelize, PostgreSQL, React, Redux Toolkit, Tailwind CSS.

### Stock & Coin Live: realtime market dashboard

Live: [market.adharul.my.id](https://market.adharul.my.id) · Code: [github.com/i-adharul/stock-coin-live](https://github.com/i-adharul/stock-coin-live)

![Stock & Coin Live markets page](images/stock-coin-live.png)

- One server-side poller pushes only the changed prices to every open browser over Socket.IO, so external API calls do not grow with the number of visitors.
- Prices, company profiles, and news are cached in Redis, so pages keep working with an "old data" warning when a provider fails.
- Express, Socket.IO, Redis, PostgreSQL, Finnhub API, CoinGecko API, React.

### TanyaStok: AI assistant for stock questions

Live: [tanyastok.adharul.my.id](https://tanyastok.adharul.my.id) · Code: [github.com/i-adharul/tanya-stok](https://github.com/i-adharul/tanya-stok) · Alerts: [t.me/tanyastok_demo](https://t.me/tanyastok_demo)

![TanyaStok chat page](images/tanyastok.png)

- A LangGraph agent (Gemini) calls tools to answer from real database data instead of guessing, and every answer shows which tools were used.
- NestJS owns the data and authentication, FastAPI runs the agent, and the agent sends real low-stock alerts to a Telegram channel.
- NestJS, Prisma, PostgreSQL, FastAPI, LangGraph, Gemini API, Telegram Bot API, Next.js.

## Client project

### Bloom Bash: in-store tablet game and CMS (Freelance, Oct 2026 – Present)

Tablet game and role-based admin CMS for a Wacoal Bloom in-store launch activation: PRD, data model, and API spec from the client brief, client meetings from kickoff to sign-off, and an offline-first flow so the game kept running when store internet dropped.
Next.js, TypeScript, MongoDB, Zod, Gemini API, Vercel. Private client repository.

<img src="images/wacoal-bloom-bash.png" alt="Bloom Bash tablet game screen" width="280">

### Earlier projects (Hacktiv8)

- [github.com/Group-Project-Idn/pejuang-umr](https://github.com/Group-Project-Idn/pejuang-umr): multiplayer board game about surviving 12 months on a Jakarta minimum wage (team of 2; TypeScript, Next.js, Socket.IO).
- [github.com/Group-Project-Idn/anna-101](https://github.com/Group-Project-Idn/anna-101): English practice where two learners chat in real time with a Gemini tutor (team of 2; React, Express, Socket.IO).

## Skills

- **Core:** JavaScript (ES6+), TypeScript, Node.js, Express, REST API, PostgreSQL, Sequelize, React, Redux Toolkit, React Router, Next.js, HTML, CSS, Tailwind CSS, daisyUI, Jest, Supertest, Git, GitHub
- **Working knowledge:** NestJS, Prisma, MongoDB, Zod, Socket.IO, Redis (caching), Python, FastAPI, pytest, LangGraph, Gemini API, Telegram Bot API, JWT, AWS EC2, Vercel, Neon, Docker (local development)
- **Familiar (coursework):** GraphQL (Apollo), React Native, OAuth
- **Prior work experience:** SQL, Python, BigQuery, Google Cloud Platform (Cloud Functions, Cloud Scheduler), Looker Studio, Tableau, Metabase, CleverTap, Jira, Confluence

## Contact

[adharul.my.id](https://www.adharul.my.id) · [linkedin.com/in/adharul-imron](https://linkedin.com/in/adharul-imron) · [i.adharul@gmail.com](mailto:i.adharul@gmail.com) · Data portfolio: [i-adharul.github.io](https://i-adharul.github.io)
