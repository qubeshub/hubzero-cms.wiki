# Clean Vagrant installs

 - Create the `Community` Default Menu item and have it point to the `Community` article

# Menus

## Default Menu

* Default Menu should have direct assignment of Menu Item Type to action
* Default Menu structure should match desired breadcrumbs (i.e. _breadcrumbs use the Default Menu structure!!_)

## Main Menu

* Main Menu structure is how menu is displayed
* The [subnav plugin](Plugins#subnav) maps Hub components and URLs to the menu items.
* Main Menu should have a Menu Item Type set to _Menu Item Alias_ and point to the mirror Default Menu item.
* The alias for the main menu item goes into the mappings in the [subnav plugin](Plugins#subnav).