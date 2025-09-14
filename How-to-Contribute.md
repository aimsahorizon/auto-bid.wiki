# 🌱 How to Contribute: A Developer's Guide to Growing This Project

> *“Every great project is built one contribution at a time — and yours could be next.”* 💡

Welcome! Whether you're here to squash bugs, build features, clean up UI, or update documentation, this guide is your cozy corner of clarity. We’ll walk through everything **step-by-step**, and even show you **how to name your branches and write great commit messages**.

---

## 🛠️ Contribution Workflow: The "Fork & Flow" Method

Here’s the basic roadmap we’ll follow:

```
🍴 Fork → 💻 Clone → 🔗 Link to Upstream → 🌿 Branch → 🔧 Code → ✅ Commit → 📤 Push → 🔃 PR
```

---

## 1. 🍴 Fork the Project

Go to the repository’s GitHub page and click the **Fork** button (usually at the top-right). This makes your very own copy of the project where you’re free to experiment without touching the original.

Think of it as creating your own sandbox 🏖️.

---

## 2. 💻 Clone Your Fork

Bring your sandbox to your computer:

1. Cloning:

   ```bash
   git clone https://github.com/aimsahorizon/auto-bid.git
   cd project-name
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Run the development server:

   ```bash
   npm run dev
   ```

4. Open in browser:

   ```
   http://localhost:3000
   ```


You’re now inside your copy of the project—welcome aboard! 🎉

---

## 3. 🔗 Link to the Original Repo (Upstream)

This keeps your copy in sync with the real one.

```bash
git remote add upstream https://github.com/aimsahorizon/auto-bid.git
```

* `origin` = your fork
* `upstream` = the original repo

Stay updated with:

   ```bash
   git pull upstream
   ```

If there is an update, you should see output like:

   ```bash
   upstream/main
   upstream/dev
   ```

Then run the following command (in main branch):

   ```bash
   git merge upstream/main
   ```
or, in dev branch:

   ```bash
   git merge upstream/dev
   ```
if you are working on a feature branch; then after updating your dev or main, checkout to your branch and run the following:
   ```bashhttps://github.com/aimsahorizon/auto-bid/wiki/_new
   git merge dev
   ```
or
   ```bash
   git merge main
   ```

Note: 
- run the fetching and merging on upstream on your local main or dev branches respectively.
- typically, you only need your own feature branch which would be pushed directly to your fork;
- make sure to checkout in your local dev branch and update it (with fetch upstream), before creating your new feature branch.

---

## 4. 🌿 Create a Branch (Don't Touch `main`!)

We **never** commit directly to `main` or even `dev`. We create **feature branches**. We only use those for fetching updates before creating a new branch.

### 🧠 Branch Naming Rule:

We follow this friendly format:

```
your-username/label/short-description
```

### 🎨 Examples:

```bash
nekolaiv/feat/animated-hero-section
nekolaiv/fix/navbar-not-collapsing
nekolaiv/docs/update-readme-guide
```

| Part           | Meaning                           |
| -------------- | --------------------------------- |
| `nekolaiv`      | Your GitHub username              |
| `feat` / `fix` | The type of change you're making  |
| `description`  | A quick note of what you're doing |

Create a branch like this:

```bash
git checkout -b nekolaiv/feat/animated-hero-section
```

---

## 5. 🔧 Make Your Changes

Open the project in your code editor (like VSCode) and do your magic! 🎩✨

---

## 6. ✅ Write Commit Messages That Speak Clearly

Once you’ve made changes, stage them:

```bash
git add .
```

Now, it’s time to write a **commit message**.

### Option A: 💡 Let GitHub Copilot Do It

If you're using [GitHub Copilot in VSCode](https://github.com/features/copilot), it may suggest a commit message for you automatically. Accept it if it makes sense!

### Option B: ✍️ Use a Semantic Commit Message

Write commit messages like this:

```
<type>: description
```

### Examples:

```
feat: add login validation to signup form
fix: correct alignment issue in navbar
docs: improve setup instructions in README
style: tweak button hover color
```

---

## 7. 📤 Push to Your Fork

```bash
git push origin your-branch-name
```

You’ve now sent your changes from your local system to your GitHub fork.

---

## 8. 🔃 Open a Pull Request (PR)

1. Go to your GitHub fork.
2. Click **Compare & pull request**.
3. Select the base branch as `original-repo:dev`.
4. Add a descriptive title and explain what you did.
5. Hit **Create pull request**.

You’ve officially submitted your contribution! 🥳

---

## 🔁 (Optional) Keeping Your Branch Updated

If the original project has had updates since you started:

```bash
git checkout dev
git pull upstream dev
git checkout your-branch-name
git merge dev
```

This avoids merge conflicts before submitting your PR.

---

## 🤔 Who Merges to `main`?

Only maintainers can merge into the `main` branch in main repo. But don’t worry—**your contributions are still counted** when merged into `dev`.

---

## 🏷 Want to Learn the Labels?

We use labels in branch names and commits like:

* `feat`: for features
* `fix`: for bug fixes
* `docs`: for documentation
* `style`: for design tweaks
* `chore`: for things like updating dependencies
* `refactor`: for internal code restructuring

👉 Check out our full guide:
📘 [Labeling Branches & Commits →](https://github.com/aimsahorizon/auto-bid/wiki/Git-Branch-and-Commit-Labels-Guide)

---

## 🙌 Final Note

Don’t be shy. This guide is built for **you**. If anything’s unclear, feel free to ask questions or even improve this wiki!

Happy coding and welcome to the crew! 🎉🌟