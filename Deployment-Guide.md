## Supabase Database Setup

### 1. Create a [Supabase](https://supabase.com/) account

Choose a payment plan that fits your needs.
We highly recommend using Supabase as the database service, but you can fork and modify the code to support other database platforms if desired.

### 2. Upload the database schema

Refer to the schema discussion:
[https://github.com/epicourier-team/Epicourier-Web/discussions/45](https://github.com/epicourier-team/Epicourier-Web/discussions/45)

### 3. Build the recipe and ingredient database

Follow the data pipeline guide to construct the recipe and ingredient tables:
[https://github.com/epicourier-team/Epicourier-Web/blob/main/data/README.md](https://github.com/epicourier-team/Epicourier-Web/blob/main/data/README.md)

### 4. Upload CSV files to Supabase

Supabase supports bulk CSV uploads.
Be sure to upload tables in the correct order, considering foreign key dependencies.
For example, rows in the `recipe_ingredient_map` table must be inserted **after** uploading both the `recipe` and `ingredient` tables.


## Deploying the Next.js Project

### 1. Configure environment variables

Create a `.env` file under the `web/` directory and set your Supabase API keys:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_key
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
SUPABASE_SERVICE_ROLE_KEY=your_key
```

### 2. Connect the project to [Vercel](https://vercel.com/)

We recommend deploying with **Vercel**, though you can use any other platform that suits your needs.

When configuring your deployment:

* Add the environment variables listed above to your platform settings.
* Set the root directory to **`web`**.


## Deploying the FastAPI Project

### 1. Configure environment variables

Create a `.env` file under the `backend/` directory and set your Supabase and Gemini API keys:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_key
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
GEMINI_KEY=your_key
```

### 2. Connect the project to [HuggingFace](https://huggingface.co/)

We recommend deploying with **HuggingFace Space**, though you can use any other platform that fits your setup.

When configuring your deployment:

* Add the environment variables listed above to your platform settings.
* Set the root directory to **`backend`**.
* For huggingface, you can just add `backend` folder for version control, using `git subtree`.
* After successful deployment, you should have swagger ui doc page in `<your-domain>/docs`

<img width="1245" height="704" alt="Screenshot 2025-11-05 at 23 28 47" src="https://github.com/user-attachments/assets/2e97df7c-9f1f-4a00-b5c8-7c7155ac513e" />
[https://epicourierteam-epicourier-backend.hf.space/docs](https://epicourierteam-epicourier-backend.hf.space/docs)




### ✅ Additional Notes

* Ensure the **frontend (Next.js)** and **backend (FastAPI)** are both live before testing endpoints.
* Supabase and Gemini API keys must remain **private**; never commit `.env` files to your repository.
* If deployment fails, check environment variable scopes and project root paths.
