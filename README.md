<img src="assets/banner.svg" alt="Meet Gajjar — Full Stack Developer" width="100%">

I'm **Meet Gajjar**, a full stack developer and software tester building **secure, local-first web applications** products where the user keeps control of their data and every layer, from the database to the browser, is built to be understood and maintained.

I'm currently building **Northvault** and **Smart Bill AI** (below), and I'm **open to full-stack roles**.

## Selected work

| Project | What it does | Stack |
| --- | --- | --- |
| **[Northvault](https://github.com/meetgajjar04/northvault)** | Zero-knowledge encrypted file vault. Files are encrypted in the browser with AES-256-GCM before upload; the API only stores ciphertext and wrapped keys. Read-only imports from Google Drive, Dropbox and OneDrive, a documented threat model, Docker Compose deployment and 144 automated tests. | FastAPI · Next.js 16 · TypeScript · PostgreSQL · MongoDB · Docker |
| **[Smart Bill AI](https://github.com/meetgajjar04/Smart-Bill)** | Local-first bill manager. OCR and a local LLM read utility bills, Python verifies every figure the model reports, and the app tracks due dates, forecasts spend and flags unusual bills — without sending documents to a paid API. | FastAPI · React · MySQL/MariaDB · Tesseract · Ollama · Docker |

## What I work with

| Layer | Tools |
| --- | --- |
| Frontend | React, Next.js, TypeScript, Vite, CSS Modules, Chart.js |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy, REST APIs, PyJWT |
| Data | PostgreSQL, MySQL/MariaDB, MongoDB, SQLite, Alembic |
| AI & OCR | Ollama, Tesseract, validation pipelines around model output |
| Delivery | Docker Compose, GitHub Actions, Caddy, Vercel, Git |

## How I build

- **Keys and data stay with the user.** In Northvault, encryption and key wrapping happen in the browser and the server is treated as untrusted for plaintext. In Smart Bill AI, documents and models stay on the local machine.
- **AI output is verified, not trusted.** Smart Bill AI lets the model extract and explain, while Python computes and checks every number before it reaches the screen.
- **Ship the whole thing.** Migrations, tests at the auth and crypto boundaries, CI and deployment notes are part of the feature — not follow-up work.

## Contact

- Email: [meetgajjar29@gmail.com](mailto:meetgajjar29@gmail.com)
- LinkedIn: [meet-gajjar-98713a263](https://www.linkedin.com/in/meet-gajjar-98713a263/)
- Instagram: [@meetgajjar04](https://www.instagram.com/meetgajjar04/)
