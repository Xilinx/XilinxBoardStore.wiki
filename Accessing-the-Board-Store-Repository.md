_### Contact Xilinx for how to enable this feature. Write an email to : 'danielm@xilinx.com'_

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