# Initial Setup Flow for the Contributor

This guide walks you through the one-time setup required before you can contribute to the XilinxBoardStore repository.

> **Important — Branch Selection:** Contributions go to a release-specific branch, not always `master`. Before running any `git` commands in this guide, check the [current branch accepting contributions](https://github.com/Xilinx/XilinxBoardStore/wiki/Current-Branch-for-Contribution) and substitute it wherever `<branch>` appears.

---

## Step 1 — Create a GitHub Account and Fork the Repository

1. If you don't already have one, create a GitHub account at [github.com](https://github.com).

2. Install a Git client if needed:
   - **Windows:** Download [Git for Windows](https://git-scm.com/download/win), which includes Git Bash.
   - **Linux:** Git is typically pre-installed. If not, install it via your package manager.

3. Navigate to the [XilinxBoardStore repository](https://github.com/Xilinx/XilinxBoardStore) and click **Fork** (top-right) to create a copy under your GitHub account. See [GitHub's forking guide](https://help.github.com/articles/fork-a-repo) for details.

---

## Step 2 — Configure a Proxy (If Required)

Skip this step if you can connect directly to GitHub. If you are working behind a corporate firewall, configure your proxy settings before cloning:

```bash
git config --global https.proxy "https://<proxy-address>:<port>"
git config --global http.proxy "http://<proxy-address>:<port>"
```

Replace the values with your actual proxy address and port. If you are unsure whether a proxy is needed, attempt the clone in Step 4 first — if Git cannot connect to GitHub.com, return here and configure the proxy. Contact your IT administrator for the correct values.

---

## Step 3 — Configure Git Identity

Create a working directory and configure your Git username and email:

```bash
mkdir <WORKING_DIR>
cd <WORKING_DIR>

git config --global user.name "<YOUR_GITHUB_USERNAME>"
git config --global user.email "your_email@your_company.com"
```

---

## Step 4 — Clone the Forked Repository

Clone your fork into a local directory, targeting the correct contribution branch:

**Windows (Git Bash):**
```bash
cd <WORKING_DIR>
mkdir MY_GIT_REPO1 && cd MY_GIT_REPO1
git clone https://github.com/<USER>/XilinxBoardStore.git -b <branch>
```

**Linux:**
```bash
cd <WORKING_DIR>
mkdir MY_GIT_REPO1 && cd MY_GIT_REPO1
git clone https://<USER>@github.com/<USER>/XilinxBoardStore.git -b <branch>
```

Enter your GitHub credentials when prompted. Once complete, verify the clone succeeded:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore
git status
```

Your local repository is now ready. Proceed to the relevant guide for your next step:

- [Adding a New XItem to the Repository](https://github.com/Xilinx/XilinxBoardStore/wiki/Adding-a-New-XItem-to-the-Repository)
- [Modify an XItem in the Repository](https://github.com/Xilinx/XilinxBoardStore/wiki/Modify-an-XItem-in-the-Repository)
