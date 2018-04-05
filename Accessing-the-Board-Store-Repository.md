_### Contact Xilinx for how to enable this feature_

# Vivado Tcl Flow

### Set the download path to the xhub
```tcl
set_property LOCAL_ROOT_DIR {/home/my_board_store} [xhub::get_xstores xilinx_board_store]
```

### Get the initial meta data files
```tcl
xhub::refresh_catalog [xhub::get_xstores xilinx_board_store]
```

### Get the list of xitems available in the store
```tcl
xhub::get_xitems
You can run "report_property" on individual object to see list of properties e.g
report_property [lindex [xhub::get_xitems] 0]
```

### Install all or selected xitems
```tcl
xhub::install [xhub::get_xitems]
xhub::install [xhub::get_xitems *myboard*]
```

### Uninstall all or selected xitems
```tcl
xhub::uninstall [xhub::get_xitems]
xhub::uninstall [xhub::get_xitems *myboard*]
```

### Update all or selected xitems
```tcl
xhub::update [xhub::get_xitems]
xhub::update [xhub::get_xitems *myboard*]
```
***

# GUI Flow
> **_The screenshots have been updated to the upcoming Vivado 2018.1 release_**

## Install to global Board Repository
The global board repository paths are inferred to each new project and inferred only once during new project creation. 

In the menu bar, go choose *Tools->Settings->Board Repository Defaults*

* Select a download location
* Click Apply
* Click Refresh Catalog button
* Click Install latest version
* Click OK

![Figure 1 - Tool Settings](https://github.com/Xilinx/XilinxBoardStore/blob/master/images/tool-settings_board-repository_tab.JPG)

## Install to per project Board Repository

![Figure 2 - Project Settings](https://github.com/Xilinx/XilinxBoardStore/blob/master/images/tool-settings_project-settings_board-repository_tab.JPG)