# 🏷️ Git Branch & Commit Labels Guide

> _“Consistent labels = cleaner history, easier collaboration, and happier contributors.”_ ✨

In this guide, you’ll learn about the **labels we use** when naming Git branches and writing commit messages. This helps keep our work readable, searchable, and standardized—especially when working in teams.

---

## 🎯 Why Use Labels?

Think of labels as **shorthand tags** that describe what your change is about.

They help us:
- 📚 Understand the purpose of each change quickly  
- 🔍 Filter and search PRs and commits easily  
- 🚦 Automate tasks like changelogs or releases (if we add that later!)

---

## 🏷️ List of Labels

| Label      | Use this when...                                         | Example Branch Name                           | Example Commit                                  |
|------------|-----------------------------------------------------------|------------------------------------------------|--------------------------------------------------|
| `feat`     | You’re adding a new feature                               | `nikolai/feat/image-uploader`                 | `feat: add drag-and-drop image upload`          |
| `fix`      | You’re fixing a bug 🐛                                    | `nikolai/fix/button-hover-bug`                | `fix: correct hover state of submit button`     |
| `docs`     | You're editing or adding documentation                    | `nikolai/docs/setup-instructions`             | `docs: update README with environment steps`    |
| `style`    | You’re changing **visuals or formatting** (no logic)     | `nikolai/style/navbar-gradient-update`        | `style: apply modern gradient to navbar`        |
| `chore`    | You’re doing **non-feature** tasks (e.g., updates)       | `nikolai/chore/update-deps`                   | `chore: bump Next.js to latest version`         |
| `refactor` | You’re reorganizing or rewriting code (no logic change)  | `nikolai/refactor/clean-dashboard-code`       | `refactor: simplify dashboard layout component` |
| `test`     | You’re adding or editing tests                           | `nikolai/test/add-api-unit-tests`             | `test: add test for auth middleware`            |
| `ci`       | You’re updating continuous integration configs/pipelines | `nikolai/ci/add-vercel-deploy-hook`           | `ci: add GitHub Actions workflow for PR checks` |

---

## ✅ Quick Reference Cheat Sheet

- `feat`: 🚀 New functionality  
- `fix`: 🛠️ Bug squashing  
- `docs`: 📄 Documentation only  
- `style`: 🎨 CSS or UI polish  
- `chore`: 🔧 Maintenance stuff  
- `refactor`: ♻️ Code cleanup  
- `test`: 🧪 Unit or integration tests  
- `ci`: ⚙️ Automation & pipelines  

---

## ✨ Best Practices

1. **Use one label per branch/commit** (unless you have a very good reason).
2. **Keep descriptions short but clear**.  
   - ❌ `feat: stuff`  
   - ✅ `feat: add dark mode toggle`
3. **Don’t use labels that don’t exist in this list**, unless you’re extending the system in discussion with the team.

---

## 🚧 In Case You’re Not Sure

Here’s a quick way to decide:

| Ask Yourself...                                  | Likely Label |
|--------------------------------------------------|--------------|
| “Am I adding something new?”                     | `feat`       |
| “Am I fixing something broken?”                  | `fix`        |
| “Am I improving documentation or instructions?”  | `docs`       |
| “Did I touch only CSS or UI details?”            | `style`      |
| “Am I reorganizing code without new behavior?”   | `refactor`   |
| “Is this a setup/config thing, not code logic?”  | `chore` or `ci` |
| “Is this only about testing?”                    | `test`       |

---

## 💬 Want to Suggest New Labels?

Feel free to open a discussion or PR with your suggestion!  
We love evolving our workflow with the team’s input. 🧠💡