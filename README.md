# 🚀 Comprehensive Git Practice Project — *Student Portal System*

### 🧭 Project Overview

You’ll simulate working on a small “Student Portal System” where multiple developers are adding features like:

* A **Login system**
* A **Student records page**
* A **Dashboard**

This project helps you practice **branching**, **merging**, **conflict resolution**, **rebasing**, **tags**, and **remote workflows** — all essential for real-world Git use.

---

## 🏗️ Step 1: Setup

```bash
# Create project folder
mkdir student-portal
cd student-portal

# Initialize a Git repo
git init
```

Create a simple project structure:

```
student-portal/
│
├── login.py
├── dashboard.py
└── students.py
```

Then:

```bash
echo "print('Login system placeholder')" > login.py
git add .
git commit -m "Initial commit: added base project structure"
```

---

## 🌿 Step 2: Create Feature Branches

You’ll now create **feature branches** for each part of the system.

```bash
# Create and switch to a new branch
git checkout -b feature-login
```

Edit `login.py`:

```python
def login(user, password):
    if user == "admin" and password == "1234":
        return "Login successful"
    else:
        return "Login failed"

print(login("admin", "1234"))
```

Then commit:

```bash
git add login.py
git commit -m "Added login functionality"
```

---

## 🧩 Step 3: Create Another Branch From Main

```bash
git checkout main
git checkout -b feature-dashboard
```

Edit `dashboard.py`:

```python
def show_dashboard(user):
    return f"Welcome, {user}!"

print(show_dashboard("Admin"))
```

Commit it:

```bash
git add dashboard.py
git commit -m "Added dashboard functionality"
```

---

## 🔀 Step 4: Merge Branches

Now you’ll simulate integrating team work.

```bash
# Switch to main
git checkout main

# Merge login feature
git merge feature-login -m "Merge login feature"

# Merge dashboard feature
git merge feature-dashboard -m "Merge dashboard feature"
```

---

## ⚠️ Step 5: Create and Resolve a Merge Conflict

To simulate a **conflict**, edit `dashboard.py` in both `main` and `feature-dashboard`.

**In `main`:**

```python
def show_dashboard(user):
    return f"Welcome to the system, {user}!"
```

**In `feature-dashboard`:**

```python
def show_dashboard(user):
    return f"Hello {user}, you have 3 new notifications!"
```

Then try merging again:

```bash
git checkout main
git merge feature-dashboard
```

Git will detect a conflict.
Open the file, fix it manually:

```python
def show_dashboard(user):
    return f"Welcome {user}, enjoy your personalized dashboard!"
```

Then:

```bash
git add dashboard.py
git commit -m "Resolved merge conflict in dashboard.py"
```

---

## 🧱 Step 6: Work with Remote

1. Create a **GitHub repo** called `student-portal`
2. Link your local repo:

   ```bash
   git remote add origin https://github.com/<your-username>/student-portal.git
   git branch -M main
   git push -u origin main
   ```
3. Push feature branches too:

   ```bash
   git push origin feature-login
   git push origin feature-dashboard
   ```

---

## 🕹️ Step 7: Rebase Practice

Let’s assume you updated `main` and now want your feature to include those changes cleanly.

```bash
git checkout feature-login
git rebase main
```

If any conflicts appear, fix and continue:

```bash
git add .
git rebase --continue
```

---

## 🏷️ Step 8: Version Tagging

Tag stable versions:

```bash
git tag -a v1.0 -m "Stable version with login and dashboard"
git push origin v1.0
```

---

## 🧠 Step 9: Extra Practice

Try:

```bash
git log --oneline --graph --decorate --all
git stash
git stash apply
git revert <commit-hash>
git reset --soft HEAD~1
git clean -fd
```

---

## 🧩 Optional Advanced Tasks

* Create a **feature-students** branch for `students.py`
* Add a **README.md**
* Simulate a **pull request** on GitHub
* Create a `.gitignore` file
* Practice `git cherry-pick` with one commit from another branch

---

## 💡 Pro Tips

* Use detailed commit messages:
  `"Added validation to login"` instead of `"fixed stuff"`.
* Always pull before you push (`git pull origin main`).
* Use `git diff` to see what changed.
* Try rebasing instead of merging occasionally — to see the difference in commit history.

---

Would y
