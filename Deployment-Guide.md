# 🥗 Epicourier Backend Deployment Guide (with ngrok)

This document explains how to connect your **Next.js frontend** with the **FastAPI backend** using a **local + ngrok** setup.
This approach allows developers to work locally while still testing production-like integrations without deploying to external platforms such as Vercel or Hugging Face.

---

## 🧩 Supabase Database Setup

### 1️⃣ Create a [Supabase](https://supabase.com/) account

Choose any free or paid plan.
Supabase will serve as the main database for storing recipe, ingredient, and tag data.

---

### 2️⃣ Upload the database schema

Refer to the schema discussion below for the latest table definitions and relationships:
📎 [Schema Discussion #45](https://github.com/epicourier-team/Epicourier-Web/discussions/45)

---

### 3️⃣ Build the recipe and ingredient database

Follow the data pipeline guide to prepare and format your data:
📄 [Data README](https://github.com/epicourier-team/Epicourier-Web/blob/main/data/README.md)

---

### 4️⃣ Upload CSV files to Supabase

Supabase supports direct CSV uploads.

⚠️ **Upload order matters** — follow foreign key dependencies carefully:

1. `Ingredient`
2. `Recipe`
3. `Recipe-Ingredient_Map`
4. `RecipeTag`
5. `Recipe-Tag_Map`

---

## 💻 Running the FastAPI Backend Locally

### 1️⃣ Configure environment variables

Create a `.env` file inside the `backend/` directory:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GEMINI_KEY=your_gemini_api_key

# For frontend access (use localhost for local dev)
BACKEND_URL=http://localhost:8000
```

> ⚠️ Never commit `.env` to GitHub.
> Keep it listed in `.gitignore`.

---

### 2️⃣ Start the FastAPI server

Option A — using Makefile:

```bash
make dev
```

Option B — manually:

```bash
python -m uvicorn api.index:app --reload --host 0.0.0.0 --port 8000
```

Now the backend should be live at:
👉 [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 🌐 Exposing Your Backend with ngrok

To let your frontend or teammates access your local backend remotely,
you can use **ngrok** to create a secure, temporary public URL.

### 1️⃣ Install and run ngrok

```bash
ngrok http 8000
```

You’ll see output like:

```
Forwarding  https://f3a2-98-115-12-44.ngrok-free.app -> http://localhost:8000
```

---

### 2️⃣ Update your `.env` file

Edit the `BACKEND_URL` in your `web/.env` file to match the ngrok URL:

```bash
BACKEND_URL=https://f3a2-98-115-12-44.ngrok-free.app
```

This allows the **Next.js frontend** to connect to your backend running on your local machine through the tunnel.

If you are using deployed Next.js frontend to connect to server, you should set environment variable in the deployment platform.

---

### 3️⃣ Verify your setup

Start your frontend (`npm run dev`) and open the app.
Your requests to `BACKEND_URL` should now be routed through the ngrok tunnel.

You can also test directly in your browser:

```
https://f3a2-98-115-12-44.ngrok-free.app/docs
```

---

### ⚙️ Notes

| Item                 | Description                                                                        |
| -------------------- | ---------------------------------------------------------------------------------- |
| **Session Expiry**   | ngrok free URLs expire after ~8 hours. Restart ngrok to get a new one.             |
| **Environment Sync** | Update `BACKEND_URL` each time you restart ngrok.                                  |
| **Security**         | Avoid sharing your ngrok URL publicly. It gives open access to your local backend. |
| **Permanent URLs**   | For persistent access, consider deploying to Render, Railway, or Cloud Run later.  |

---

## ✅ Quick Recap

| Task                | Command                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| Run backend locally | `python -m uvicorn api.index:app --reload --port 8000`                     |
| Start ngrok tunnel  | `ngrok http 8000`                                                          |
| Update environment  | Edit `BACKEND_URL` in `.env`                                               |
| Access API docs     | [http://localhost:8000/docs](http://localhost:8000/docs) or your ngrok URL |

