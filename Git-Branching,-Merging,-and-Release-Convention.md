This document defines the branching, merging, and release policy for this repository.
It follows a **structured GitFlow-inspired** workflow with clear naming, review, and release rules.

---

## 🧭 Goals

* Keep `main` always **stable and deployable**
* Ensure **traceability** between issues, commits, and releases
* Require **review and CI** for every change
* Maintain a **clear, full merge history**
* Use **semantic versioning** for all releases

---

## 🌳 Branch Types and Naming Rules

### ✅ Naming Convention

```
<type>/<issue-number>-<short-description>
```

For large, multi-domain features (e.g., backend + frontend + AI), sub-branches may be created under the main feature branch:

```
<issue-number>-<type>/<short-description>/<domain>
```

| Branch Type | Purpose                                 | Example                     |
| ----------- | --------------------------------------- | --------------------------- |
| **feature** | Add or modify a feature                 | `123-feature/add-login-api` |
| **fix**     | Fix a bug or small issue                | `89-fix/handle-null-user`   |
| **release** | Prepare a release (test, docs, cleanup) | `release/1.2.0`             |
| **hotfix**  | Urgent production fix                   | `145-hotfix/critical-crash` |
| **chore**   | Project settings not related to feature development | `18-chore/create-issue-template` |

> 🔹 Always use lowercase and hyphens.
> 🔹 Include the **issue number** (without `#`) immediately after the branch type.
> 🔹 Avoid special characters like `#`, `_`, or spaces.
> 🔹 For large features, use the `/domain` suffix to organize sub-branches (e.g., `backend`, `frontend`, `model`, `infra`).

---

### 🧩 Multi-Domain Feature Workflow

When multiple teams work on a single feature (e.g., backend, frontend, AI model):

1. Create a main feature branch:

   ```bash
   git checkout main
   git pull
   git checkout -b feature/456-user-recommendation
   ```
2. Each domain creates its own sub-branch from that feature branch:

   ```bash
   git checkout feature/456-user-recommendation
   git checkout -b feature/456-user-recommendation/backend
   git checkout -b feature/456-user-recommendation/frontend
   git checkout -b feature/456-user-recommendation/model
   ```
3. Each domain develops independently and opens a **PR to the parent feature branch**
   (`feature/456-user-recommendation`), not to `main`.
4. After all domain branches are merged into the parent feature branch and verified:
   open a **final PR** from `feature/456-user-recommendation` → `main`.
5. Follow the standard PR rules (2 reviewers, CI pass, merge commit via GitHub UI).

<img alt="git branching workflow" src="https://github.com/user-attachments/assets/79712839-430c-44b9-9de5-b84e47e12a39" />

---

### 💡 Example Workflow

```bash
git checkout main
git pull
git checkout -b feature/123-add-login-api
```

When the PR is opened, include in the description:

```
Fixes #123
```

GitHub will automatically link and close that issue once merged.

---

## 🔒 Main Branch Protection Rules

| Rule                                          | Description                                                |
| --------------------------------------------- | ---------------------------------------------------------- |
| 🚫 **No direct commits or pushes**            | Commits to `main` are blocked by branch protection.        |
| 🚫 **No local merges**                        | Never run `git merge` into `main` locally.                 |
| ✅ **Merge only through GitHub UI**            | Use the “**Create a merge commit**” option in GitHub.      |
| 👥 **At least 2 reviewer approvals required** | PR cannot be merged until two reviewers approve.           |
| 🧾 **Merge commit message**                   | Use GitHub’s default merge message (no custom formatting). |
| ⚙️ **CI/CD checks**                           | All tests must pass before merge.                          |

> 🔐 These rules should be enforced through **Repository → Settings → Branch Protection Rules**.

---

## 🔀 Merge Policy

| Policy                     | Description                                                        |
| -------------------------- | ------------------------------------------------------------------ |
| **Use PRs for all merges** | Every branch must be merged through a Pull Request.                |
| **Review required**        | Two reviewers minimum.                                             |
| **Merge method**           | ✅ Use **“Create a merge commit”** (no squash/rebase).              |
| **Merge message**          | Use GitHub’s **auto-generated default** message.                   |
| **History preservation**   | This ensures each branch remains visible and traceable in history. |

**Why Merge Commits (not Squash/Rebase)?**

* Full branch history preserved
* Easier debugging (see when and why changes landed)
* Works best with GitHub’s automatic changelog and release notes

---

## 🔁 Branch Workflow

### 1. Feature or Fix Development

```bash
git checkout main
git pull
git checkout -b feature/123-add-login-api
```

* Commit changes frequently.
* Follow the [[Commit Message Convention](https://chatgpt.com/g/g-p-6805b609c3388191889d7ecf7056ccf2-jinpiti-chatjinpt/c/commit-style-guide.md)](./commit-style-guide.md).
* Open a PR to merge into `main`.
* Add description like:

  ```
  Fixes #123
  ```
* Wait for 2 approvals + CI pass → merge via GitHub UI.

---

### 2. Release Preparation

```bash
git checkout main
git pull
git checkout -b release/1.2.0
```

* Conduct tests, polish docs, fix small bugs.
* When stable:

  * Open a PR to merge `release/1.2.0` → `main`
  * Merge via GitHub UI (merge commit)
  * Tag the release:

    ```bash
    git tag -a v1.2.0 -m "Release v1.2.0"
    git push origin v1.2.0
    ```

---

### 3. Hotfix Workflow

```bash
git checkout main
git pull
git checkout -b hotfix/145-critical-crash
```

* Fix the urgent issue.
* Open a PR to merge → `main`
* Merge via GitHub UI after approvals and tests.
* Tag and push:

  ```bash
  git tag -a v1.2.1 -m "Hotfix v1.2.1"
  git push origin v1.2.1
  ```

---

## 🚀 Release Management

### Creating a Release

1. Go to **Releases → Draft a new release**
2. Choose or create a tag (e.g., `v1.2.0`)
3. Add title & release notes (or click **Generate release notes**)
4. Optionally mark as **Pre-release**
5. Click **Publish release**

### Editing or Deleting

* ✏️ Edit release details via the pencil icon
* 🗑️ Delete via the trash icon (tag remains)

---

## 🏷️ Tagging Rules

| Type             | Format        | Example       |
| ---------------- | ------------- | ------------- |
| Stable Release   | `vX.Y.Z`      | `v1.3.0`      |
| Hotfix Release   | `vX.Y.Z+1`    | `v1.3.1`      |
| Pre-release / RC | `vX.Y.Z-rc.N` | `v1.3.0-rc.1` |

Follow [[Semantic Versioning 2.0.0](https://semver.org/)](https://semver.org/):

* **MAJOR (X)** → Breaking change
* **MINOR (Y)** → New feature
* **PATCH (Z)** → Bug fix

---

## 🧠 Summary Table

| Phase           | Action                            | Branch Example              | Merge Target | Merge Method | PR Requirements  |
| --------------- | --------------------------------- | --------------------------- | ------------ | ------------ | ---------------- |
| Develop feature | `git checkout -b feature/123-...` | `feature/123-add-login-api` | → main       | Merge commit | ≥ 2 reviews + CI |
| Fix minor bug   | `git checkout -b fix/89-...`      | `fix/89-handle-null-user`   | → main       | Merge commit | ≥ 2 reviews + CI |
| Prepare release | `git checkout -b release/1.2.0`   | `release/1.2.0`             | → main       | Merge commit | ≥ 2 reviews + CI |
| Deploy release  | Tag version                       | `v1.2.0`                    | —            | —            | —                |
| Urgent fix      | `git checkout -b hotfix/145-...`  | `hotfix/145-critical-crash` | → main       | Merge commit | ≥ 2 reviews + CI |

---

## ⚙️ GitHub Settings Checklist

In your repository → **Settings → Branches → Branch protection rules:**

| Setting                                        | Value                              |
| ---------------------------------------------- | ---------------------------------- |
| Branch name pattern                            | `main`                             |
| Require pull request reviews before merging    | ✅ Minimum **2** reviewers          |
| Require status checks to pass before merging   | ✅ Enable all required CI workflows |
| Require conversation resolution before merging | ✅ Enabled                          |
| Allow force pushes                             | ❌ Disabled                         |
| Allow deletions                                | ❌ Disabled                         |
| Allow merge commits                            | ✅ Enabled                          |
| Allow squash merges                            | ❌ Disabled                         |
| Allow rebase merges                            | ❌ Disabled                         |

---

## 📚 References

* [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
* [Semantic Versioning 2.0.0](https://semver.org/)
* [GitHub Docs: Managing Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
* [Atlassian GitFlow Guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)