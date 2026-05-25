# Adding a New XItem to the Repository

> **Important — Branch Selection:** Contributions go to a release-specific branch, not always `master`. Before running any `git` commands in this guide, check the [current branch accepting contributions](https://github.com/Xilinx/XilinxBoardStore/wiki/Current-Branch-for-Contribution) and substitute it wherever `<branch>` appears.

---

## Step 1 — Create and Develop Your Board Data Files

Start by familiarizing yourself with the [Board File Structure](https://github.com/Xilinx/XilinxBoardStore/wiki/Board-File-Structure), which defines the required directory layout and XML components used by Vivado to represent a board.

An [example board file](https://github.com/Xilinx/XilinxBoardStore/tree/2018.1-dev/boards/example_vendor/example_board) is available in the repository and can be used as a reference or starting point. Adapt this example to your specific board while maintaining compliance with the defined structure.

Detailed guidance on the supported board file elements is provided in the [Vivado Design Suite User Guide (UG895)](https://docs.amd.com/r/en-US/ug895-vivado-system-level-design-entry/Board-File), under the **Board File** section. For a step-by-step walkthrough of each XML element using the example board as a reference — with inline attribute descriptions and direct links to the corresponding UG895 sections — see the [Board File Creation Guide: From Example to Custom Board](https://github.com/Xilinx/XilinxBoardStore/wiki/Board-File-Creation-Guide:-From-Example-to-Custom-Board).

Once your board files are ready, validate them using the [Vivado Board File Linter](https://docs.amd.com/r/en-US/ug895-vivado-system-level-design-entry/Board-File-Linter). The linter checks the correctness and completeness of the XML files and identifies common structural and syntax issues before submission.

Before proceeding, your board data files must be complete, validated, and ready to contribute.

---

## Step 2 — Copy the Board Data Files into the Cloned Repository

> If you have not yet cloned the repository, follow the [Initial Setup Flow for the Contributor](https://github.com/Xilinx/XilinxBoardStore/wiki/Initial-Setup-Flow-for-the-Contributor) first.

Create the appropriate directory structure under `boards/` and copy your files into it:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore

# Create a subdirectory for your company (if it does not already exist)
mkdir boards/<MY_COMPANY>

# Create a subdirectory for your new board
mkdir boards/<MY_COMPANY>/<MY_NEW_BOARD_SHORT_NAME>

# Copy your board data files into the new directory
cp -r <MY_DEVELOPED_BOARD>/* boards/<MY_COMPANY>/<MY_NEW_BOARD_SHORT_NAME>/
```

---

## Step 3 — Generate the xitem.json Metadata File

The `xitem.json` file is used by the Board Store engine to index your board. It contains a brief description of the board data files along with revision history, author information, and related metadata. This file is saved directly in the board directory.

To generate it, use the provided Python utility. Run `--help` for the full list of options:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore

python ./utility/generate_xitem_json.py \
  --board_file   ./boards/<MY_COMPANY>/<MY_NEW_BOARD_SHORT_NAME>/board.xml \
  --output_file  ./boards/<MY_COMPANY>/<MY_NEW_BOARD_SHORT_NAME>/xitem.json \
  --company_display_name <OWNER_COMPANY_DISPLAY_NAME> \
  --company_url  <OWNER_COMPANY_URL> \
  --author       <OWNER_NAME_FOR_THIS_BOARD>
```

Confirm the file was generated:

```bash
ls ./boards/<MY_COMPANY>/<MY_NEW_BOARD_SHORT_NAME>/xitem.json
```

For more details on the utility, see: [Utility script to create xitem.json from board.xml](https://github.com/Xilinx/XilinxBoardStore/wiki/Utility-script-to-create-xitem-file-from-board.xml)

---

## Step 4 — Test the xitem in Vivado (Optional but Recommended)

Before submitting a pull request, you can validate your changes locally to confirm that the new board xitem loads and is detected correctly in Vivado. This step reduces review cycles and avoids common issues caught during gatekeeper review.

Follow the procedure at: [Testing a Pull Request Before Requesting the Merge](https://github.com/Xilinx/XilinxBoardStore/wiki/Appowner-Testing-Pull-Request)

---

## Step 5 — Commit and Submit a Pull Request

Stage, commit, and push your changes to your fork:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore

git checkout <branch>
git add .
git status
git commit -m "Add board data files for <MY_NEW_BOARD_SHORT_NAME>"
git push
```

Once pushed, open a pull request from your fork on GitHub. The XilinxBoardStore gatekeepers are notified automatically and will review your submission. See [GitHub's guide on creating a pull request](https://help.github.com/articles/about-pull-requests/) for details.
