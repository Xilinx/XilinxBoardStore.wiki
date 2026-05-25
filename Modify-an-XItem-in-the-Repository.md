 # Modify an XItem in the Repository

> **Important — Branch Selection:** Contributions go to a release-specific branch, not always `master`. Before running any `git` commands in this guide, check the [current branch accepting contributions](https://github.com/Xilinx/XilinxBoardStore/wiki/Current-Branch-for-Contribution) and substitute it wherever `<branch>` appears.

> **xitem Ownership:** Only the designated xitem owner may increment the xitem revision number. If you are not the owner of the xitem you are modifying, your pull request will be routed to the owner for approval before the revision number is updated and the change becomes visible to users via `xhub::refresh_catalog`.

---

## Step 1 — Update the Board Data Files

Navigate to the board directory in your cloned repository and edit the relevant files:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore/boards/<MY_COMPANY>/<MY_BOARD_SHORT_NAME>
```

Modify one or more of the three board data files as needed:

| File | When to modify |
|------|----------------|
| `board.xml` | Interface changes, new peripherals, component updates, pin mapping corrections |
| `part0_pins.xml` | Pin location or I/O standard corrections |
| `preset.xml` | IP parameter updates for any interface |

After editing, re-validate the files using the [Vivado Board File Linter](https://docs.amd.com/r/en-US/ug895-vivado-system-level-design-entry/Board-File-Linter) before proceeding.

---

## Step 2 — Update the xitem.json Metadata

Every modification to board data files must be accompanied by an update to the board's `xitem.json` file. This signals to Vivado that a new version of the xitem is available when users run `xhub::refresh_catalog`.

Regenerate `xitem.json` using the utility script:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore

python ./utility/generate_xitem_json.py \
  --board_file   ./boards/<MY_COMPANY>/<MY_BOARD_SHORT_NAME>/board.xml \
  --output_file  ./boards/<MY_COMPANY>/<MY_BOARD_SHORT_NAME>/xitem.json \
  --company_display_name <OWNER_COMPANY_DISPLAY_NAME> \
  --company_url  <OWNER_COMPANY_URL> \
  --author       <OWNER_NAME_FOR_THIS_BOARD>
```

Increment the revision number in `xitem.json` to reflect the update. For details on the utility options, see: [Utility script to create xitem.json from board.xml](https://github.com/Xilinx/XilinxBoardStore/wiki/Utility-script-to-create-xitem-file-from-board.xml)

---

## Step 3 — Update the Store Catalog File

After modifying the board files, update the xitem entry in the store catalog JSON file located in the `catalog/` directory. The catalog file name matches the target Vivado release branch (e.g., `vivado_2024.2.json` for the `2024.2` branch).

For instructions on adding or updating an xitem entry in the catalog file, see: [Utility script to add xitem entry in store catalog file](https://github.com/Xilinx/XilinxBoardStore/wiki/Utility-script-to-add-xitem-entry-in-store-catalog-file)

> **Removing a board:** If you are removing an existing xitem entirely, delete its entry from the catalog JSON file in addition to removing the board directory from `boards/`.

---

## Step 4 — Test the Changes in Vivado (Optional but Recommended)

Before submitting a pull request, validate the updated xitem locally to confirm it loads and is detected correctly in Vivado. This step catches issues before gatekeeper review and reduces unnecessary back-and-forth.

Follow the procedure at: [Testing a Pull Request Before Requesting the Merge](https://github.com/Xilinx/XilinxBoardStore/wiki/Appowner-Testing-Pull-Request)

---

## Step 5 — Commit and Submit a Pull Request

Stage, commit, and push your changes to your fork:

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxBoardStore

git checkout <branch>
git add .
git status
git commit -m "Update board data files for <MY_BOARD_SHORT_NAME>"
git push
```

Once pushed, open a pull request from your fork on GitHub. The XilinxBoardStore gatekeepers are notified automatically. If you are not the xitem owner, the gatekeeper will assign the PR to the owner for review and approval before merging. See [GitHub's guide on creating a pull request](https://help.github.com/articles/about-pull-requests/) for details.
