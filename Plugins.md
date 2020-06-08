# Plugins

## subnav

### Summary

This plugin allows for components or article pages to "belong to" a main menu item (making it active in the main menu).  This is done by assigning components or URLs to a [main menu alias](Hub-Management#Main-Menu).  For example, if you have a main menu item with alias `myitem`, and you want `com_projects` to make the `myitem` menu entry active when the Projects component is active, under `Component Mappings` of the plugin, you would have an entry on a line that says:

```
com_projects,myitem
```

### Coding

**Where's most of the code?**: 
* Subnav menu item alias in Main Menu is listed in data-subnav attribute of body element (bmc/index.php)
* Rest of implementation is in JavaScript (bmc/assets/js/hub.js):

## menurouter