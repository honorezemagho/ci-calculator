# CI Assignment: Make the Checks Pass

This repository contains a small Python calculator and **two automatic checks (CI)**.
Both checks are currently **failing** ❌. Your job is to fix them, one at a time, and send your work in a **pull request**.

| Check | What it tests | Test file |
|-------|---------------|-----------|
| **1 - Test add** | The `add` function | `test_add.py` |
| **2 - Test multiply** | The `multiply` function | `test_multiply.py` |

You only need to edit **one file**: `calculator.py`.
Do **not** edit the test files or the files in `.github/`.

**You are done when:** your pull request shows two green checks ✅✅ and you have asked `@honorezemagho` for a review.

---

## Before you start

You need Git installed, a GitHub account, and an SSH key added to your GitHub account.
Test your SSH connection:

```bash
ssh -T git@github.com
```

You should see: `Hi YOUR-USERNAME! You've successfully authenticated...`
If not, fix your SSH key first (GitHub → Settings → SSH and GPG keys).

---

## Part A: Set up

### Step 1: Fork the repository

1. On this repository's GitHub page, click **Fork** (top right).
2. Click **Create fork**.

You now have your own copy at `github.com/YOUR-USERNAME/ci-calculator`.

### Step 2: Enable the checks on your fork

On **your fork**, open the **Actions** tab and click
**"I understand my workflows, go ahead and enable them"**.

### Step 3: Clone your fork with SSH

On your fork, click **Code → SSH** and copy the address. Then:

```bash
git clone git@github.com:YOUR-USERNAME/ci-calculator.git
cd ci-calculator
```

Replace `YOUR-USERNAME` with your GitHub username. The address must start with `git@github.com:`, not `https://`.

You will work on the `main` branch. You do not need to create another branch.

---

## Part B: Fix check 1 (Test add)

### Step 4: Fix the `add` function

The first check fails with this message:

```
FAILED test_add.py::test_add - assert -1 == 5
```

The test calls `add(2, 3)` and expects `5`, but the function returned `-1`.

Open `calculator.py` and look at the `add` function: it **subtracts** instead of adding.
Change `return a - b` to `return a + b`.

### Step 5: Commit and push

```bash
git status
git add calculator.py
git commit -m "Fix add function"
git push
```

### Step 6: Open the pull request

1. Go to your fork on GitHub and click **Contribute → Open pull request**.
2. Check the top line: the **base repository** is `honorezemagho/ci-calculator` (branch `main`)
   and the **head repository** is your fork (branch `main`).
3. Title: `Fix CI - Your Full Name`.
4. Click **Create pull request**.

Look at the checks at the bottom of the pull request:

- **1 - Test add** should be green ✅
- **2 - Test multiply** is still red ❌ (this is expected, you fix it next)

> If the checks say **"waiting for approval"**, the teacher has to allow them to run.
> While you wait, you can see the same results in the **Actions** tab of your fork.

---

## Part C: Fix check 2 (Test multiply)

### Step 7: Fix the `multiply` function

Click **Details** next to **2 - Test multiply**. You will see:

```
FAILED test_multiply.py::test_multiply - assert 5 == 6
```

The test calls `multiply(2, 3)` and expects `6`, but the function returned `5`.

Look at the `multiply` function in `calculator.py`: it **adds** instead of multiplying.
Change `return a + b` to `return a * b` **in the `multiply` function only**.

### Step 8: Commit and push again

```bash
git add calculator.py
git commit -m "Fix multiply function"
git push
```

You do **not** create a new pull request. The new commit is added to the existing one automatically, and the checks run again.

Both checks should now be green ✅✅.

---

## Part D: Ask for the review

### Step 9: Mention the reviewer

On your pull request, write this comment and click **Comment**:

```
@honorezemagho both checks pass, ready for review.
```

---

## Checklist

- [ ] I forked the repository and cloned **my fork** using SSH
- [ ] My pull request goes from my fork to `honorezemagho/ci-calculator`
- [ ] My pull request has two commits (one for each fix)
- [ ] **1 - Test add** is green ✅
- [ ] **2 - Test multiply** is green ✅
- [ ] I mentioned `@honorezemagho` in a comment

## Common problems

| Problem | Solution |
|---------|----------|
| `Permission denied (publickey)` | Your SSH key is not set up. Run `ssh -T git@github.com` and fix it first. |
| Git asks for a username and password | You cloned with HTTPS. Run `git remote set-url origin git@github.com:YOUR-USERNAME/ci-calculator.git` |
| `git push` says permission denied to `honorezemagho/ci-calculator` | You cloned the original repository instead of your fork. Run the `git remote set-url` command above. |
| Nothing appears in the Actions tab of my fork | You did not enable Actions (Step 2). Enable it, then push a new commit. |
| A check is still red after my fix | Click **Details**, read the message, fix `calculator.py`, then commit and push again. |

## Optional: run the tests on your computer

```bash
pip install pytest
pytest
```
