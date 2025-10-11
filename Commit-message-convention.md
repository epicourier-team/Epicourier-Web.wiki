<h1>📝 Commit Message Convention</h1>
<h2>1. Overview</h2>
<p>This document defines a consistent and minimal commit message convention for this project.<br>
All commits must include a clear prefix (<code inline="">feat</code> or <code inline="">fix</code>) and a concise but specific description.<br>
We <strong>do not use scopes (parentheses)</strong> after the prefix.</p>
<hr>
<h2>2. Commit Message Format</h2>
<pre><code>&lt;type&gt;: &lt;description&gt;

[optional body]

[optional footer(s)]
</code></pre>
<p><strong>Examples:</strong></p>
<pre><code class="language-bash">feat: add JWT token refresh mechanism
fix: prevent crash when user ID is missing
</code></pre>
<hr>
<h2>3. Allowed Types</h2>

Type | Meaning | SemVer Impact
-- | -- | --
feat | Adds a new feature | MINOR
fix | Fixes a bug | PATCH
docs | Documentation only | –
style | Code style or formatting (no logic change) | –
refactor | Code improvement without behavior change | –
test | Add or modify tests | –
chore | Build, dependency, or config updates | –


<hr>
<h2>7. Recommended Style Summary</h2>
<ul>
<li>
<p>Use <strong>lowercase</strong> and <strong>imperative verbs</strong>.</p>
</li>
<li>
<p>Keep the subject line <strong>under 50 characters</strong> when possible.</p>
</li>
<li>
<p><strong>Do not use parentheses or scopes</strong> after <code inline="">feat</code> or <code inline="">fix</code>.</p>
</li>
<li>
<p>Do <strong>not</strong> end the subject line with a period (<code inline="">.</code>).</p>
</li>
<li>
<p>Leave a blank line before the body or footer.</p>
</li>
</ul>
<hr>
<h2>8. Example Summary</h2>
<pre><code class="language-bash"># Add a new feature
feat: add dark mode toggle in settings

# Fix a bug
fix: prevent dropdown from closing when clicking inside

# Refactor without behavior change
refactor: remove redundant helper functions

# Documentation update
docs: update README with setup instructions

# Configuration or dependency update
chore: add CI workflow for automated testing
</code></pre>
<hr>
<h2>9. References</h2>
<ul>
<li>
<p><a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits 1.0.0</a></p>
</li>
<li>
<p><a href="https://semver.org/">Semantic Versioning 2.0.0</a></p>
</li>
</ul>
<hr>
<p>Would you like me to make a <strong>shorter version (one-page style)</strong> for quick reference, like a team cheat sheet (<code inline="">docs/commit-style-guide.md</code>)?</p></body></html>Got it 👍 — here’s an updated version of the Markdown document that **removes the use of parentheses `()` after `feat` or `fix`** and defines a simpler, cleaner convention that matches your preference.
This version is fully GitHub-Wiki-ready.

---

# 📝 Commit Message Convention

## 1. Overview

This document defines a consistent and minimal commit message convention for this project.
All commits must include a clear prefix (`feat` or `fix`) and a concise but specific description.
We **do not use scopes (parentheses)** after the prefix.

---

## 2. Commit Message Format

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

## 3. Allowed Types

| Type         | Meaning                                    | SemVer Impact |
| ------------ | ------------------------------------------ | ------------- |
| **feat**     | Adds a new feature                         | MINOR         |
| **fix**      | Fixes a bug                                | PATCH         |
| **docs**     | Documentation only                         | –             |
| **style**    | Code style or formatting (no logic change) | –             |
| **refactor** | Code improvement without behavior change   | –             |
| **test**     | Add or modify tests                        | –             |
| **chore**    | Build, dependency, or config updates       | –             |

---

## 4. Writing Rules

1. **Prefix every commit with `feat:` or `fix:`.**
   Avoid vague words like `update`, `change`, or `improve`.

2. **Descriptions must be short but specific.**

   * Explain what changed and why, in one concise sentence.
   * Example:

     ```bash
     fix: handle null user data on profile page
     ```

3. **Use the imperative mood** (“add,” “remove,” “fix,” not “added,” “removed,” “fixed”).

   * ✅ `feat: add new validation for email input`
   * ❌ `feat: added new validation for email input`

4. **Body (optional):**

   * Use when context or reasoning is needed.
   * Leave one blank line before the body.

5. **Footer (optional):**

   * Use for metadata such as breaking changes or issue references.
   * Example:

     ```
     BREAKING CHANGE: renamed config field "path" to "src"
     Refs: #123
     ```

---

## 5. Breaking Changes

Breaking changes must be explicitly indicated using either:

* an exclamation mark (`!`) after the type, or
* a `BREAKING CHANGE:` footer.

**Examples:**

```bash
feat!: change response format to include metadata

BREAKING CHANGE: response now includes a "meta" field
```

---

## 6. Example Comparison

### ❌ Negative Examples

| Commit Message      | What’s Wrong                                          |
| ------------------- | ----------------------------------------------------- |
| `update code`       | Too vague — doesn’t describe the change.              |
| `fix bug`           | Lacks details about the problem.                      |
| `feat: add feature` | Redundant — “feature” adds no information.            |
| `fix: typo`         | Minor typo should be labeled as `style:` or `chore:`. |

---

### ✅ Good Examples

| Commit Message                                 | Explanation                              |
| ---------------------------------------------- | ---------------------------------------- |
| `feat: support OAuth2.0 login flow`            | Clearly describes the new functionality. |
| `fix: resolve infinite redirect on 404 page`   | Specifies both context and issue.        |
| `refactor: simplify modal component rendering` | Describes an internal improvement.       |
| `chore: bump axios from 1.3.2 to 1.4.0`        | Indicates dependency update.             |
| `feat!: rename /users endpoint to /accounts`   | Breaking change clearly marked.          |

---

## 7. Recommended Style Summary

* Use **lowercase** and **imperative verbs**.
* Keep the subject line **under 50 characters** when possible.
* **Do not use parentheses or scopes** after `feat` or `fix`.
* Do **not** end the subject line with a period (`.`).
* Leave a blank line before the body or footer.

---

## 8. Example Summary

```bash
# Add a new feature
feat: add dark mode toggle in settings

# Fix a bug
fix: prevent dropdown from closing when clicking inside

# Refactor without behavior change
refactor: remove redundant helper functions

# Documentation update
docs: update README with setup instructions

# Configuration or dependency update
chore: add CI workflow for automated testing
```

---

## 9. References

* [[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/)
* [[Semantic Versioning 2.0.0](https://semver.org/)](https://semver.org/)
