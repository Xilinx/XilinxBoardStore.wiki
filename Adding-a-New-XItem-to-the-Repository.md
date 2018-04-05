**Important information about Git branch in this document**

Although most of the contributions typically target the *master* branch, the actual branch accepting contributions depends on the Vivado release and needs to be checked on this [page](Current-Branch-for-Contribution).

In this document, the Git branch can be refereed as *master* or *\<branch\>* but the exact [Git branch name](Current-Branch-for-Contribution) should be used for all the Git commands of this document.

# How to Contribute a New XItem
The expectation is that you have already developed the board data file and are ready to contribute to xilinx board store.

Note: Additional information about Creating new board files can be found inside the [Vivado Design Suite User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_4/ug895-vivado-system-level-design-entry.pdf#nameddest=xBoardInterfaceFile)(UG895)

## My First xitem to the XilinxBoardStore

If you have not already cloned the repository, then clone the latest repository.

```bash
cd XilinxTclStore
git checkout <branch>
git fetch origin <branch>
```

### Create the Xitem json metadata File
The xitem json is used by the Board Store engine. It includes the list of brief details about board data file along with revision history, author and so forth. The xitem JSON is saved under the board directory and is named xitem.json

To generate a new xitem.json file, use the following python script or you can manually write it:

[Utility-script-to-create-xitem-file-from-board-xml](https://github.com/Xilinx/XilinxBoardStore/wiki/Utility-script-to-create-xitem-file-from-board.xml)

### Add new Xitem entry in the store catalog file
