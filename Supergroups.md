# Creating menus

Main navigation menus are created on the frontend through the group's **Manage Groups Pages**. 

- When creating or editing a new page, on the right is a dropdown menu for "Category." If the "menu" category has already been created, then go ahead and select it.
- If you do not see "menu" as an option, then go ahead and create it by selecting "other." Give your category a name of "menu" and associate it with any color you'd like and save.
- Any page that uses this "menu" category will be included as part of the main navigation. Pages that do not have the "menu" category can still be published, it just will not show up on the main navigation bar. 

# Customized CSS and JS

## Template

As of 4/2020, the main.css styles were broken up into SASS partial files located under `template/assets/css/layout` and are imported into `template/assets/css/main.scss`

If any changes are made to the partials, you must recompile `main.scss` for it to take effect.

Template JS files are located under `template/assets/js/`

## Pages

There are two ways you can add custom CSS or JS for pages for supergroups. Both have pros and cons

### Add to the template

One way, is to add your files to the template directory `template/assets/css` and `template/assets/js` respectively. Then link it in your `index.php` file (located under `template/index.php`):

```php
Document::addStyleSheet($base . '/assets/css/yourfile.css?v=' . filemtime(__DIR__ . '/assets/css/yourfile.css'));

Document::addScript($base . '/assets/js/yourfile.js?v=' . filemtime(__DIR__ . '/assets/js/yourfile.js'));
```
- We add it this way to avoid cashing issues we commonly see on the hub.

Pros: 
- Since it's in the template, these are called throughout the supergroup

Cons:
- Any changes that need to be made to these files will have to go through Gitlab approval and a QUBES admin will need to pull in the changes into production. 

### Add via the frontend

Another way to add custom CSS and JS is to utilize the frontend. You can go to your groups Manage Group Pages and click "upload images/files." Upload your file and at the top of your page use HubZero's group include:

```php
<group:include type="stylesheet" source="/uploads/css/yourcss.css"/>

<group:include type="script" source="/uploads/css/yourjs.js"/>
```
- Note: Make sure in your ckEditor that you have selected "source" as your mode. 

Pros: 
- Updating stylings is easy since you can just go in and replace the css file at any time without having to relay on Gitlab and an admin pulling in your code to update the template
- Uploading JS files and using a group include is one way to get around getting admin approval for using javascript on a single page.

# Page overrides

If your users are not going to be updating their own pages, it might be easier to create your pages without using the Hubs frontend ckEditor. In your group's directory, you can create a pages directory: `groups/1234/pages`

You will want to match the name of your file to the alias that you will be using for the url. For example:

`about.php` will result in `https://qubeshub.org/community/groups/yourgroup/about`

There isn't a way to link this to the main menu through the backend. However, you can cheat this utilizing the front end. 
1. Going to your groups **Manage Group Pages**, create a new page for your "about" page. 
2. Give your page a title as normal, for alias, it needs to match the name of your php file. So in this case, "about"
3. Fill in some random text for your content area
4. From "Category" select "menu" (or create it if you haven't already)
5. When you save it, it will create a menu item on your main navigatation and use your page override for the content

# Database

[HubZero documentation](https://help.hubzero.org/documentation/22/webdevs/supergroups/databases)

To set up the CMS to automatically create a supergroup database, run the following SQL command:

```sql
GRANT CREATE, DROP ON `sg\_%`.* TO root@localhost;
```

This sets up a user privilege that allows for the database to be created when the group is switched to a supergroup. The relevant code is located [here](https://github.com/qubeshub/hubzero-cms/blob/0ad5061095d6d1090a12f1129a923fb913cf2e08/app/components/com_groups/admin/controllers/manage.php#L551). Here is a [MySQL GRANTS Tutorial](https://www.mysqltutorial.org/mysql-administration/mysql-show-grants/) if you need the background.

If you already have a supergroup, you can manually create the database with the following command:

```sql
CREATE DATABASE IF NOT EXISTS `sg_<groupcn>`;
```

where `<groupcn>` is the short url name for the group.

# Components

https://help.hubzero.org/documentation/22/webdevs/supergroups/components

Path to supergroup component: `JPATH_GROUPCOMPONENT`

## Namespacing

Namespaces *must* follow the same convention as sitewide components, i.e. of the form

```Components\<name>\Models```

Ideally, namespaces would not conflict with existing sitewide components. As of right now, this is not possible. For example, `com_courses` can only exist sitewide or as a supergroup component.

### Refactor

Allow group cn pre-namespaces, e.g.

```Coursesource\Components\<name>\Models```

To work, we would need to override `plg_system_supergroup` which handles the router segments for supergroups. Example code (line 58 of `supergroup.php`):

```
$nsname = ucfirst($cn) . '\\Components\\' . ucfirst($active) . '\\Site\\Router';
$name = '\\Components\\' . ucfirst($active) . '\\Site\\Router';
$alt  = '\\Components\\' . ucfirst($active) . '\\Router';
```

Also would need to find where in code the sitewise component is called (if names conflict).

## Routing and URLs

### Example

URL: `https://example.com/community/groups/coursesource/courses/genetics/edit`

Query parameters (from `Request::query()`):
 - Itemid: 165 
 - option: com_groups
 - view: groups
 - layout: display
 - controller: groups
 - task: view
 - cn: coursesource
 - active: courses
 - action: genetics

 - Step 1: `app/components/com_groups/site/router.php::parse()`
   - `active` gets set to `courses`, the supergroup component, and then `handleGroupComponents()` is called.
   - `handleGroupComponents()` documentation states: *Special function that takes all extra query params and prefixes them. This is needeed when users use controller & task query string params which conflict with the groups component controller & task query string params. Prefixing them and setting the original key to what the GroupsParseRoute method generates. Then the supergroup system plugin rewrites them back after we made it through to the group component.*
   - Thus, we can set `task` to `save` for the supergroup component, even though the group task is `view` (based on the router parsing the segments).
 - Step 2: The task for the groups component is `view` (set in the router `parse` function), and thus `app/components/com_groups/site/controllers/groups.php::viewTask()` will be called
   - The tab is set to `overview`, and if there is a supergroup component, `$overviewContent` gets set to the output of the `Helpers\View::superGroupComponents($this->view->group, $vars['active'])` function. Note that the second argument that gets sent is the `active` query parameter, which is the name of the supergroup component.
   - The following function gets called to parse route segments from URL: `Event::trigger('onBeforeRenderSuperGroupComponent', array());`, which is located in `core/plugins/system/supergroup/supergroup.php`. In other words, the router for the supergroup component is called.
 - Step 3: 