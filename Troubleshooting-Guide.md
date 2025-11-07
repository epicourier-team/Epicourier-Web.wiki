# 🛠️ Troubleshooting Guide

This guide helps you resolve common issues when installing, running, or testing **Epicourier**, the full-stack web application for AI-based meal planning and nutrition tracking.

---

## ⚙️ Environment Setup Issues

### **1. Node.js Version Too Low**

**Symptom:**

```
SyntaxError: Unexpected token '??' or '?.'
```

**Cause:**
Epicourier requires **Node.js v20.0.0 or higher**.
Older versions don’t support modern ECMAScript syntax used in the project.

**Fix:**

```bash
node -v
# If version < 20, upgrade:
nvm install 20
nvm use 20
```

---

### **2. Missing Dependencies After Cloning**

**Symptom:**

```
Error: Cannot find module 'next' or 'react'
```

**Cause:**
Dependencies weren’t installed after cloning the repository.

**Fix:**

```bash
cd web
npm install
```

Then start the development server:

```bash
npm run dev
```

---

### **3. TypeScript Compilation Errors**

**Symptom:**

```
Type error: Cannot find name 'React' or missing type declarations
```

**Cause:**
TypeScript is not installed globally or locally.

**Fix:**

```bash
npm install -g typescript
npm install --save-dev typescript @types/react @types/node
```

Then re-run the build:

```bash
npm run dev
```

---

## 💻 Development Server Problems

### **4. Server Doesn’t Start or Stays Blank**

**Symptom:**
Browser shows a blank page or console displays `Module not found`.

**Cause:**
Incorrect working directory — running from the root instead of `web`.

**Fix:**

```bash
cd web
npm run dev
```

Visit: [http://localhost:3000](http://localhost:3000)

---

### **5. Port Already in Use**

**Symptom:**

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Fix:**
Terminate any existing Next.js processes:

```bash
npx kill-port 3000
```

Then rerun:

```bash
npm run dev
```

---

## 🧪 Testing Issues

### **6. Jest Tests Fail Immediately**

**Symptom:**

```
Jest encountered an unexpected token
```

**Cause:**
The testing environment may not have been initialized correctly after dependency changes.

**Fix:**

1. Clear Jest cache

   ```bash
   npx jest --clearCache
   ```
2. Reinstall dependencies

   ```bash
   npm ci
   ```
3. Run tests again

   ```bash
   npm run test
   ```

---

## ☁️ Deployment Issues

### **7. Deployment to Vercel Fails**

**Symptom:**

```
Build failed because of missing environment variables or wrong build directory
```

**Possible Causes & Fixes:**

* Ensure you are deploying the `web` directory:

  * In **Vercel Project Settings → Build & Output Settings → Root Directory**, set:

    ```
    web
    ```
* If using environment variables (e.g. Supabase keys), make sure they’re defined in **Vercel → Settings → Environment Variables**.

---

### **8. FastAPI or Supabase Connection Errors**

**Symptom (Frontend Console):**

```
FetchError: request to http://localhost:8000 failed
```

**Cause:**
The backend API isn’t running or the deployment URL is incorrect.

**Fix:**

* During local testing, ensure your FastAPI backend is running:

  ```bash
  uvicorn api.index:app --reload --host 0.0.0.0 --port 8000
  ```
* In production, update your frontend `.env` file:

  ```
  NEXT_PUBLIC_API_BASE_URL=https://your-backend.vercel.app
  ```

---

## 🧩 General Tips

* Always run commands **inside the `web/` directory**.
* Delete `node_modules` and reinstall if errors persist:

  ```bash
  rm -rf node_modules
  npm install
  ```
* Keep `npm` and `npx` updated:

  ```bash
  npm install -g npm
  ```

---

## 📚 Related Resources

| Document               | Description                 | Link                                                                                                 |
| ---------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Installation Guide** | Setup steps for development | [INSTALL.md ›](https://github.com/epicourier-team/Epicourier-Web/blob/main/INSTALL.md)               |
| **Software Overview**  | Understand the architecture | [Wiki › Software Overview](https://github.com/epicourier-team/Epicourier-Web/wiki/Software-Overview) |
| **Deployment Guide**   | Deploy Epicourier on Vercel | [Wiki › Deployment Guide](https://github.com/epicourier-team/Epicourier-Web/wiki/Deployment-Guide)   |
| **Contribution Guide** | Tips for contributors       | [CONTRIBUTE.md ›](https://github.com/epicourier-team/Epicourier-Web/blob/main/CONTRIBUTE.md)         |