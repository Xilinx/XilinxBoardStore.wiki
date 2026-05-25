# XilinxBoardStore
Welcome to the **Xilinx Board Store** — an open-source repository of board data files for use with the AMD Vivado Design Suite.

## What Are Board Data Files?

Board data files describe the physical hardware of an FPGA or SoC development board to Vivado. When you select a board in a Vivado project, these files allow the tool to automatically recognize and configure on-board interfaces — such as DDR memory, Ethernet, UART, GPIO, and more — based on the board's actual hardware connections. This eliminates the need to manually look up pin assignments and IP settings, accelerating your design setup.

## What is the Board Store?

The Board Store is a community-maintained collection of board data files contributed by AMD, third-party board vendors, and the broader user community. It provides a single location where you can find board support for a wide range of development boards and immediately use them within Vivado's IP Catalog and IP Integrator.

> **Supported from:** Vivado 2019.1 and later

## How the Repository is Organized

Each entry in the Board Store is called an **xitem** — a versioned collection of board data files for a specific board. Every xitem has a designated **owner** who is responsible for its accuracy and maintenance.

The repository uses a three-role model to ensure quality:

| Role | Responsibility |
|------|----------------|
| **Contributor** | Submits new boards or updates to existing boards via pull requests. |
| **xitem Owner** | Reviews and approves changes to their specific board's files. Contributions are only accepted from or approved by the designated owner. |
| **AMD Gatekeeper** | Oversees the entire repository, reviews all pull requests, and controls merges into the main branch. |


To contribute, either by adding a new board as a xitem, or by modifying an existing xitem, please send an email to:
xilinx_store_support@amd.com

------------------------------
## User Access to the Xilinx Board Store
Depending on your goal, there are two ways to access the Board Store:

| Goal | Method |
|------|--------|
| **Use an existing board** in a Vivado project | Install boards directly from within Vivado using the built-in `xhub` Tcl commands |
| **Contribute** a new board or update an existing one | Clone the GitHub repository and submit a pull request |

### Quick Start: Installing Boards via Vivado Tcl Console

The `xhub` commands let you browse, install, and manage boards without leaving Vivado.

**Step 1 — Refresh the Board Store catalog:**
```tcl
xhub::refresh_catalog [xhub::get_xstores xilinx_board_store]
```

**Step 2 — Install boards:**
```tcl
# Install all available boards
xhub::install [xhub::get_xitems]

# Or install a specific board (wildcard supported)
xhub::install [xhub::get_xitems *myboard*]
```

**Step 3 — Make installed boards available in your project:**
```tcl
set_param board.repoPaths [get_property LOCAL_ROOT_DIR [xhub::get_xstores xilinx_board_store]]
```

Once set, the installed boards appear in the Vivado **Board** selection dialog and are available in the IP Catalog and IP Integrator.

For the complete step-by-step guide, see: [How to use the Xilinx Board Store](https://github.com/Xilinx/XilinxBoardStore/wiki/Accessing-the-Board-Store-Repository)


------------------------------
## How to Contribute a New board data files to the Repository
Contributing follows a simple progression. Before starting, confirm the correct target branch on the [Current Branch for Contribution](https://github.com/Xilinx/XilinxBoardStore/wiki/Current-Branch-for-Contribution) page — contributions go to a release-specific branch, not always `master`.

| Step | What it covers | Guide |
|------|----------------|-------|
| **1. Set up your environment** | Create a GitHub account, fork the repository, configure Git, and clone the correct branch | [Initial Setup Flow for the Contributor](https://github.com/Xilinx/XilinxBoardStore/wiki/Initial-Setup-Flow-for-the-Contributor) |
| **2a. Add a new board** | Create board data files, generate the `xitem.json` metadata, validate with the board file linter, and submit a pull request | [Adding a New XItem to the Repository](https://github.com/Xilinx/XilinxBoardStore/wiki/Adding-a-New-XItem-to-the-Repository) |
| **2b. Update an existing board** | Modify board files and update the corresponding catalog entry | [Modify an XItem in the Repository](https://github.com/Xilinx/XilinxBoardStore/wiki/Modify-an-XItem-in-the-Repository) |
------------------------------

## Workflow between the Contributor, the Gate Keeper and the XItem Owner
The review process has two paths depending on who is submitting the change:

| Scenario | Flow |
|----------|------|
| **xitem Owner submitting their own board** | Owner submits PR → Gatekeeper verifies revision number → Gatekeeper merges |
| **Contributor updating a board they don't own** | Contributor submits PR → Gatekeeper assigns to xitem Owner → Owner reviews and approves → Gatekeeper merges |

> **Key rule:** Only the xitem owner may increment the xitem revision number. A new revision makes the update visible to all users via `xhub::refresh_catalog`.

For the full process, see: [Workflow for submitting an update to the Xilinx Board Store](https://github.com/Xilinx/XilinxBoardStore/wiki/Workflow-Contributor-Gatekeeper-XItemOwner)
[Workflow for submitting an update to the Xilinx Board Store](Workflow-Contributor-Gatekeeper-XItemOwner)

------------------------------

## For the XItem Owner
Before raising a pull request, contributors are responsible for locally validating their board in Vivado. This ensures the xitem loads and is detected correctly prior to review, reducing unnecessary back-and-forth during the approval process.

| Step | What it does |
|------|--------------|
| **Set up a local store** | Create a local download directory and point Vivado's `xhub` to it |
| **Patch in the new board** | Copy the board files from the cloned repo into the local store directory |
| **Update the catalog** | Run the utility script to add the xitem entry to the local store catalog |
| **Verify in Vivado** | Trigger a catalog refresh and confirm the board appears in the xitem list |

> **Before raising a pull request:** Complete this validation locally and confirm the board loads correctly in Vivado. Submitting a pre-validated PR reduces review cycles and avoids unnecessary back-and-forth with the xitem owner.

For the full testing procedure, see: [How to test the pull request before requesting the merge](https://github.com/Xilinx/XilinxBoardStore/wiki/Appowner-Testing-Pull-Request)


------------------------------

## Vivado Releases that are Accepting Contributions

[Which Vivado releases and Git branches are opened for contributions?](Current-Branch-for-Contribution)

------------------------------

## For the Gate Keeper
The AMD Gatekeeper coordinates the final stage of the review process — triaging incoming pull requests, routing them to the right xitem owners, and completing the merge once all approvals are confirmed.

| Responsibility | Details |
|----------------|---------|
| **Triage the PR** | Review the incoming pull request and identify which xitem(s) are affected |
| **Notify xitem Owner(s)** | Assign the PR to the relevant owner(s) for review — a single PR may span multiple xitems, each requiring its own owner's sign-off |
| **Verify approval** | Confirm the xitem owner has blessed the changes and incremented the revision number |
| **Merge and close** | Merge the PR into the repository, add a closing comment, and close the pull request |

> **For new xitems:** Before closing, also add the corresponding entry to the `xstore.json` catalog file so the board becomes discoverable in the store.

For the full merge procedure, see: [How to merge a pull request after blessing from the App Owner](https://github.com/Xilinx/XilinxBoardStore/wiki/Gatekeeper-Merging-Pull-Request)

------------------------------

## Pull Request Rejected? Board File Validation and Debugging
Before opening a pull request, all three board files — `board.xml`, `part0_pins.xml`, and `preset.xml` — must be complete, consistent, and locally validated. The table below summarizes the most common reasons pull requests are rejected:

| Category | Common Issue |
|----------|--------------|
| **Structure** | One or more required files are missing or placed in a subdirectory |
| **Mapping** | Logical ports declared in `board.xml` but not mapped to physical pins |
| **Pins** | Pin names referenced in `board.xml` are not defined in `part0_pins.xml` |
| **Presets** | Stale or mismatched preset entries in `preset.xml` |
| **Hygiene** | Debug artifacts (`.log`, `.jou`, `.str`) included in the commit |

> Run the **board file linter** on all three XML files and generate a correct `xitem.json` using the provided Python utility script before raising a pull request.

For the complete validation checklist and debugging guidance, see: [Board File Validation and Debugging Guide](https://github.com/Xilinx/XilinxBoardStore/wiki/Board-File-Validation-and-Debugging-Guide)


------------------------------

## Frequently Asked Questions

[Click here to access the FAQ page](FAQ)

------------------------------
