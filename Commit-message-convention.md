# 🚀 Commit Style Guide (Cheat Sheet)

## ✅ Format

```
<type>: <description>

[optional body]

[optional footer(s)]
```

**Examples:**

```bash
feat: add JWT token refresh mechanism
fix: prevent crash when user ID is missing
```

---

## 🔖 Allowed Types

| Type         | Purpose                               |
| ------------ | ------------------------------------- |
| **feat**     | Add a new feature                     |
| **fix**      | Fix a bug                             |
| **docs**     | Documentation updates                 |
| **style**    | Formatting or style only              |
| **refactor** | Code improvement (no behavior change) |
| **test**     | Add or modify tests                   |
| **chore**    | Config, dependency, or CI updates     |

---

## ✏️ Writing Rules

* Always start with **`feat:`** or **`fix:`**
* Keep it **short but specific** (what + why)
* Use **imperative verbs** (`add`, `remove`, `fix`, not `added` or `fixed`)
* No parentheses or scopes (❌ `feat(ui):` → ✅ `feat:`)
* Don’t end with a period (`.`)
* Use lowercase for everything

---

## 🧩 Body (Optional)

The **body** provides additional context, reasoning, or details
that help others understand *why* the change was made.

**Tips:**

* Start the body **after one blank line**.
* Write in full sentences or short paragraphs.
* Include background, motivation, or side effects if needed.

**Example:**

```bash
fix: handle null user data on profile page

The API occasionally returns null for user data.
Added a null check to prevent UI from crashing.
```

---

## 🧾 Footer (Optional)

Use the **footer** for metadata such as breaking changes, issue references, or reviewers.

**Common tokens:**

* `BREAKING CHANGE:` – for incompatible updates
* `Refs:` – reference to issues or PRs
* `Reviewed-by:` – reviewer info

**Example:**

```bash
feat!: rename /users endpoint to /accounts

BREAKING CHANGE: existing clients must update API path
Refs: #123
```

---

## ⚠️ Breaking Changes

Mark major changes using `!` or a `BREAKING CHANGE:` footer.

```bash
feat!: change response format to include metadata

BREAKING CHANGE: response now includes a "meta" field
```

---

## ❌ Bad vs ✅ Good

| ❌ Bad               | ✅ Good                             |
| ------------------- | ---------------------------------- |
| `update code`       | `fix: handle null user data`       |
| `fix bug`           | `fix: resolve crash on login page` |
| `feat: add feature` | `feat: support OAuth2 login`       |

---

## 🧠 Quick Summary

* **One purpose per commit**
* **Describe what and why**
* **Use body for context, footer for metadata**
* **Stay consistent** with prefix and format

---

## 📚 Reference

* [[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/)
* [[Semantic Versioning 2.0.0](https://semver.org/)](https://semver.org/)
