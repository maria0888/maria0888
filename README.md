## Maria Clara

**Software Engineer** · Security & Applied Cryptography · Automation

I build software end to end, from backend services and automation to embedded hardware, with a focus on systems that handle sensitive data. Security is part of the architecture from day one: applied cryptography, human-in-the-loop automation and the integration of legacy enterprise platforms with modern backends.

<br>

### Core expertise

| Area | Scope |
|---|---|
| **Software development** | Backend services and REST APIs, relational databases, desktop and web interfaces, Chrome extensions, embedded C++ |
| **Applied cryptography** | Envelope encryption (AES-256-GCM), key derivation (scrypt, bcrypt), RSA, HMAC, crypto-shredding, XMLDSig signatures under ICP-Brasil |
| **Security engineering** | Threat modeling, hardening, SIEM, honeypots, network auditing, tamper-evident audit trails |
| **Secure automation** | LLM agents with tool calling behind human approval queues, least-privilege execution, offline voice interfaces |
| **Enterprise systems** | COBOL, RPG, CICS and DB2 alongside Python and REST services |

<br>

### Selected work

| Project | Problem solved | Technical highlights |
|---|---|---|
| [**secure-vault-api**](https://github.com/maria0888/secure-vault-api) | Storing sensitive files so that brute force destroys data instead of exposing it | Per-file DEKs wrapped by a scrypt-derived KEK, AES-256-GCM with AAD binding, crypto-shredding, hash-chained audit log |
| [**secure-report-bot**](https://github.com/maria0888/secure-report-bot) | Distributing personal-data reports to a group without leaking them | Admin-only release, scrypt password verification, in-memory encryption, key destruction after 3 failures, PII masking |
| [**friday-assistant**](https://github.com/maria0888/friday-assistant) | Giving an AI agent real system access without losing control | Confirmation queue for every side effect, local-only privileged actions, offline wake word, speaker verification |
| [**gestao-pro-erp**](https://github.com/maria0888/gestao-pro-erp) | Inventory, sales, scheduling and electronic invoicing for small businesses | NF-e 4.00 XML, mod-11 access key, XMLDSig signing, transactional stock with database constraints, RBAC |
| [**f1-lap-simulator**](https://github.com/maria0888/f1-lap-simulator) | Estimating lap time from vehicle physics | Quasi-steady-state solver, downforce-dependent cornering limit, friction circle, forward and backward passes |
| [**gesture-led-arduino**](https://github.com/maria0888/gesture-led-arduino) | Controlling hardware with hand gestures in real time | MediaPipe hand landmarks, debouncing, single-byte serial protocol, fail-safe firmware |

<br>

### Technology

<img src="https://skillicons.dev/icons?i=py,c,cpp,java,js,html,postgres,sqlite,fastapi,git,githubactions,cloudflare,linux,arduino,opencv&perline=15" alt="Python, C, C++, Java, JavaScript, HTML, PostgreSQL, SQLite, FastAPI, Git, GitHub Actions, Cloudflare, Linux, Arduino, OpenCV" />

**Also:** COBOL · RPG · CICS · DB2 · Bash · PowerShell · Cloudflare Workers · WebSockets · Groq · NVIDIA NIM · MediaPipe

<br>

### Engineering principles

- Secrets never live in source control; configuration fails closed when they are missing.
- Every privileged action is explicit, confirmed and auditable.
- Nothing ships without automated tests, and limitations are documented honestly.

<br>

### Education

### Courses

| Course | Institution |
|---|---|
| CS50: Introduction to Computer Science | Harvard University |
| Software Construction (Java) | MIT |
| Programming with Purpose | Princeton University |
| Cybersecurity Foundations | IBM |
| Science and Implications of Generative AI *(in progress)* | Harvard University |
