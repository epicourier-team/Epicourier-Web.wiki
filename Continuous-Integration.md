## Reference
https://vercel.com/docs/git

## ⚙️ Vercel–GitHub Integration (Default Behavior)

When your GitHub repository is connected to Vercel, preview deployments are created automatically for every pull request.

### 🔄 Workflow

* **Open PR** → Vercel builds and deploys a **Preview URL**
* **Push new commits** → Preview auto-updates
* **Merge or close PR** → Preview is cleaned up

### 💬 PR Comments

* Vercel comments on the PR with the deployment link, e.g.
  `✅ Preview ready: https://yourproject-git-feature.vercel.app`
* The comment and status check update automatically with each new commit.

<img  alt="Screenshot 2025-10-20 at 20 09 33" src="https://github.com/user-attachments/assets/99b41455-b134-4880-8730-ebad0f26c178" />



### ⚙️ Required Settings

Enable in **Vercel → Project → Settings → Git**:

* ✅ *Create Preview Deployments for all Pull Requests*
* ✅ *Comment on GitHub pull requests with deployment previews*

No extra GitHub Actions are required — everything works through the Vercel GitHub App.
