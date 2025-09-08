# Secure Flask App — Quickstart & Operator Notes

A streamlined, copy‑paste friendly version of the README with clear dev vs. prod guidance.

---

## TL;DR (Dev, HTTPS with self‑signed)

**macOS / Linux**
```bash
python -m venv venv  && source venv/bin/activate  && pip install -r requirements.txt  && cp .env.example .env  && python app.py
```

**Windows (CMD/PowerShell)**
```bat
python -m venv venv && venv\Scripts\activate && pip install -r requirements.txt && copy .env.example .env && python app.py
```

Test a login request (ignores cert validation in dev):
```bash
curl -k -X POST https://localhost:5000/login   -H "Content-Type: application/json"   -d '{"username":"testuser", "password":"testpass"}'
```

---

## What this app emphasizes
- **Safe database access:** all queries are **parameterized** to prevent SQL injection.
- **HTTPS by default in dev:** runs with a **self‑signed certificate**.
- **Secrets via environment variables:** DB credentials are read from the **environment**, not code.

---

## Step‑by‑step setup

1) **Create a virtual environment**
```bash
python -m venv venv
```

2) **Activate it**
- **Windows**
  ```bat
  venv\Scripts\activate
  ```
- **macOS/Linux**
  ```bash
  source venv/bin/activate
  ```

3) **Install dependencies**
```bash
pip install -r requirements.txt
```

4) **Configure environment**
- Copy the example file and fill in your values:
  ```bash
  # macOS/Linux
  cp .env.example .env
  # Windows
  copy .env.example .env
  ```
- Open `.env` and update database credentials.

5) **Run in development (self‑signed HTTPS)**
```bash
python app.py
```
> **Production**: run the app **behind Nginx or Apache** configured for HTTPS.

---

## Environment variables checklist (example)
Fill these (names may vary in your project):
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`

Store them in `.env`, and ensure your app loads them via `os.environ`.

---

## Production reverse proxy
A sample Nginx reverse proxy is provided in **`nginx.conf.example`**.

**High‑level flow:**
1. Client → Nginx (TLS termination)
2. Nginx → Flask app (HTTP on localhost/Unix socket)
3. Least‑privilege DB user; env‑based credentials

---

## Handy commands
- **Deactivate venv:**
  ```bash
  deactivate
  ```
- **Reinstall deps from scratch:**
  ```bash
  pip install --upgrade -r requirements.txt
  ```

---

## Troubleshooting
- **SSL errors in dev**
  - Tools may reject the self‑signed cert. Use `-k/--insecure` in curl or trust the cert locally (dev only).
- **DB connection issues**
  - Verify env vars are set, DB reachable, user/password correct, and network/firewall rules allow access.

---

## Quick security reminders
- Never hardcode credentials; use environment variables.
- Use **parameterized queries** only.
- In production, enforce HTTPS at the proxy and disable any dev certs.
