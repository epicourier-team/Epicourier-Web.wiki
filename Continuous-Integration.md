## Reference

[https://vercel.com/docs/git](https://vercel.com/docs/git)
[https://docs.codecov.com/docs](https://docs.codecov.com/docs)

---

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

<img alt="Screenshot 2025-10-20 at 20 09 33" src="https://github.com/user-attachments/assets/99b41455-b134-4880-8730-ebad0f26c178" />

### ⚙️ Required Settings

Enable in **Vercel → Project → Settings → Git**:

* ✅ *Create Preview Deployments for all Pull Requests*
* ✅ *Comment on GitHub pull requests with deployment previews*

No extra GitHub Actions are required — everything works through the Vercel GitHub App.

---

## 🧪 Codecov Integration (Test Coverage)

Epicourier-Web is also connected to **Codecov**, which automatically uploads Jest test coverage reports for each pull request.

### 🔄 Workflow

* **Run Jest Tests** → Generates coverage data (`coverage/lcov.info`)
* **Upload to Codecov** → `codecov/codecov-action@v4` handles upload
* **Pull Request Comment** → Codecov posts coverage summary and change comparison

### 📊 Coverage Badge

A live coverage badge is displayed in the project README:

[![codecov](https://codecov.io/gh/epicourier-team/Epicourier-Web/branch/main/graph/badge.svg)](https://codecov.io/gh/epicourier-team/Epicourier-Web)

If you click the badge, you can see the coverage report of current main branch.
<img alt="code coverage graph" src="https://github.com/user-attachments/assets/ac89f558-2f63-4159-ba7e-33439ab16df0" />


### ⚙️ Configuration

Enable Codecov integration by adding this step in your workflow:

```yaml
- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v4
  with:
    token: ${{ secrets.CODECOV_TOKEN }}  # optional for public repos
    directory: web/coverage
    fail_ci_if_error: true
```

This ensures each PR shows both a ✅ **Vercel Preview Deployment** and a 📊 **Coverage Report** in GitHub.

You will get comment on your pull request by Codecov like the image below.

<img alt="codecov comment on pr" src="https://github.com/user-attachments/assets/95f174e0-c5a2-475b-9c3d-6d1c876df252" />
