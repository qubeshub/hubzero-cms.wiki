# June 2019 Code Update

## Table of Contents
1. [Changelog](#changelog)
2. [Commits](#commits)
3. [Migrations](#migrations)
   1. [Plugin (Resources): Coins](#migration-coins)
   2. [Component: Login](#component-login)
   3. [Component: Members](#component-members)
   4. [Component: Publications](#component-publications)
4. [Code](#code)
   1. [Misc](#misc)
      1. [Macro Changes (formathtml)](#macro-formathtml)
      2. [Macro Changes (wiki)](#macro-wiki)
      3. [Publications CRON job](#pub-cron)
      4. [Publications Watch](#pub-watch)
      5. [Curious file](#huh)
   2. [Components](#components)
      1. [- Groups (Template Override)](#com_groups)
      2. [+ Newsletter](#com_newsletter) (**Not Necessary**)
      3. [+ Publications](#com_publications) (**Updated**)
      4. [+ Tags](#com_tags) (**Updated**)
      5. [- Users (Template Override)](#com_users)
      6. [+/- Support](#com_support) (**Updated**)
   3. [Modules](#modules)
      1. [- Report Problems (Template Override)](#mod_reportproblems)
   4. [Plugins](#plugins)
      1. [+ Groups Projects](#plg_groups_projects) (**Updated**)
      2. [+ Groups Resources](#plg_groups_resources) (**Not Necessary**)
      3. [+ Groups Usage](#plg_groups_usage) (**Updated**)
      4. [+ Projects Files](#plg_projects_files) (**Updated**)
      5. [+ Projects Publications](#plg_projects_publications) (**Updated**)
      6. [+ Publications Comments](#plg_publications_comments)
   5. [Template](#template) (**Updated**)
      1. [- Groups](#tpl_bmc-groups)
      2. [+ Login](#tpl_bmc-login)
      3. [+ Less](#tpl_bmc-less)
---

## Changelog<a name="changelog">

## Commits<a name="commits">

 - [x] Template Overrides [BMC Template]
 - [x] Newsletter Component
 - [x] Publications Component
 - [x] Tags Component
 - [ ] Groups Projects Plugin
 - [ ] Groups Resources Plugin 
 - [ ] Groups Usage Plugin
 - [ ] Projects Files Plugin
 - [ ] Projects Publications Plugin
 - [ ] Publications Comments Plugin

## Migrations<a name="migrations">

### Plugin (Resources): Coins<a name="migration-coins">

    Added extension entry for plugin "plg_resources_coins"
    Completed up() in core/plugins/resources/coins/migrations/Migration20170831000000PlgResourcesCoins.php

### Component: Login<a name="component-login">

    Updated login menu link to use `com_login`
    Updated logout menu link to use `com_login`
    Completed up() in core/components/com_login/migrations/Migration20190505000000ComLogin.php

### Component: Members<a name="component-members">

    Updated categories extension from `com_users` to `com_members`
    Completed up() in core/components/com_members/migrations/Migration20190505000000ComMembers.php

### Component: Publications<a name="component-publications">

    Completed up() in core/components/com_publications/migrations/Migration20190514144700ComPublications.php

## Code<a name="code">

### Misc<a name="misc">

#### Macro Changes (formathtml)<a name="macro-formathtml">

    core/plugins/content/formathtml/macros/file.php                                            |  39 +--
    core/plugins/content/formathtml/macros/group/announcements.php                             | 132 +++++++++++
    core/plugins/content/formathtml/macros/macro-assets/file/file.js                           |  29 +++
    core/plugins/content/formathtml/macros/macro-assets/slider/slider.js                       |  12 +-
    core/plugins/content/formathtml/macros/macro-assets/twitter/twitter.css                    | 114 ---------
    core/plugins/content/formathtml/macros/macro-assets/twitter/twitter.js                     | 292 ++---------------------
    core/plugins/content/formathtml/macros/macro-assets/twitter/twitter.png                    | Bin 3537 -> 0 bytes
    core/plugins/content/formathtml/macros/slider.php                                          |  21 +-
    core/plugins/content/formathtml/macros/twitter.php                                         |  18 +-

#### Macro Changes (wiki)<a name="macro-wiki">

    core/plugins/wiki/parserdefault/macros/file.php                                            |  36 +--
    core/plugins/wiki/parserdefault/macros/macro-assets/file/file.js                           |  29 +++
    core/plugins/wiki/parserdefault/macros/macro-assets/slider/slider.js                       |  12 +-
    core/plugins/wiki/parserdefault/macros/macro-assets/twitter/twitter.css                    | 120 ----------
    core/plugins/wiki/parserdefault/macros/macro-assets/twitter/twitter.js                     | 281 +---------------------
    core/plugins/wiki/parserdefault/macros/macro-assets/twitter/twitter.png                    | Bin 3537 -> 0 bytes
    core/plugins/wiki/parserdefault/macros/slider.php                                          |  22 +-
    core/plugins/wiki/parserdefault/macros/twitter.php                                         |  12 +-

#### Publications CRON job<a name="pub-cron">

    core/plugins/cron/publications/publications.php                                            |   9 +-
 
#### Publications Watch<a name="pub-watch">

    core/plugins/publications/watch/watch.php                                                  |   2 +-

#### Curious file<a name="huh">

    core/templates/system/group.php                                                            |   4 +-

### Components<a name="components">
    
#### [-] Groups (Template Override)<a name="com_groups">

    core/components/com_groups/site/views/groups/tmpl/view.php                                 |   2 +-

#### [+] Newsletter<a name="com_newsletter">

 - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.

    core/components/com_newsletter/site/assets/js/newsletter.js                                |   4 +-
    core/components/com_newsletter/site/controllers/mailinglists.php                           |   6 +-

#### [+] Publications<a name="com_publications">

 - [x] fa5febaddf [fix] Force file icons to certain height
 - [x] f4b98c856e [refactor] Pass `$link` to lang string (#1105)
 - [x] c83a95d9b0 [fix] Group by fix for MySQL strict mode
 - [x] 69aaebeb50 [fix] Fixes to improve accessibility
 - [x] 0a6e5a07e3 [fix] Ensure custom licenses are shown as completed
 - [x] b90b9accab [fix] Include form validation script
 - [x] babd389043 [fix] Ensure link is removed if master type blacklisted.
 - [x] 8789a5b468 [style] Formatting fix
 - [x] 5d6836b5fb [fix] Get admin interface working Some pages were missing framework or included in wrong order. Also fixes some JS syntax errors.
 - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.

    core/components/com_publications/admin/assets/js/publications.js                           |   8 +-
    core/components/com_publications/admin/language/en-GB/en-GB.com_publications.ini           |   6 +-
    core/components/com_publications/admin/views/items/tmpl/display.php                        |   6 +-
    core/components/com_publications/admin/views/items/tmpl/edit.php                           |   5 +-
    core/components/com_publications/config/config.xml                                         |   1 +
    core/components/com_publications/migrations/Migration20190514144700ComPublications.php     |  51 ++++
    core/components/com_publications/models/blocks/license.php                                 |  17 ++
    core/components/com_publications/site/controllers/curation.php                             |   8 +-
    core/components/com_publications/site/controllers/publications.php                         |   2 +-
    core/components/com_publications/site/language/en-GB/en-GB.com_publications.ini            |   2 +-
    core/components/com_publications/site/views/browse/tmpl/default.php                        |   6 +-
    core/components/com_publications/tables/publication.php                                    |   2 +-

#### [+] Tags<a name="com_tags">

 - [x] 315de25a58 [fix] Handle missing names, log user ID
 - [x] 47b8356194 [fix] Include admin tags for admins

    core/components/com_tags/admin/views/entries/tmpl/edit.php                                 |   5 +-
    core/components/com_tags/models/log.php                                                    |  33 ++-
    core/components/com_tags/site/controllers/tags.php                                         |   6 +-

#### [-] Users (Template Override)<a name="com_users">

    core/components/com_users/site/assets/css/login.css                                        |   7 +-

#### [+/-] Support<a name="com_support">

Performed a temporary override of the support component.  See [Report Problems](#mod_reportproblems) 
for more information.

### Modules<a name="modules">

#### [-] Report Problems (Template Override)<a name="mod_reportproblems">

This is a pretty big change.  Created an override for the support component, 
removed this commit, and did NOT implement these changes in the mod_reportproblems
template override.  This is a temporary fix until we move mod_reportproblems into 
the mini-dash.

 - 5420154ecf [refactor] Load ticket form as needed

    core/modules/mod_reportproblems/assets/css/mod_reportproblems.css                          | 302 -----------------------
    core/modules/mod_reportproblems/assets/js/mod_reportproblems.js                            | 201 ++--------------
    core/modules/mod_reportproblems/tmpl/default.php                                           | 129 +---------

### Plugins<a name="plugins">

#### [+] Groups Projects<a name="plg_groups_projects">

  - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.
- 
    core/plugins/groups/projects/projects.php                                                  |   2 +-

#### [+] Groups Resources<a name="plg_groups_resources">

 - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.
 
    core/plugins/groups/resources/resources.php                                                |   2 +-

#### [+] Groups Usage<a name="plg_groups_usage">

 - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.

    core/plugins/groups/usage/usage.php                                                        |   2 +-

#### [+] Projects Files<a name="plg_projects_files">

 - [x] cbd73f5c62 [refactor] Use core file type icons
 - [x] d5ad297739 [fix] Don't interfere with main menu styles
 - [x] a13036882a [fix] Icon and file name are on the same line Some reformatting and removing of whitespace.
 - [x] 9e8c5ad1ff [fix] Set positioning against body element The various cotnent containers could have `position: relative` on them which can alter how `position: absolute` co-ordinates display. So, we move the preview box to be a child of `body` and set coordinates based on that. This keeps the popup the same across varying templates.
 - [x] 0af7ce1ea3 [fix] Can now select img for pub outside project
 - [x] de78d08567 [fix] Recursively list directories to move file
 - [x] 539c1911b9 [fix] Adding block to retrieve initial file list
 - [x] 96ba03272f [style] Formatting fixes
 - [x] 8e86755ba6 [fix] Remove unwanted character

    core/plugins/projects/files/assets/css/files.css                                           | 227 +++++++++---------
    core/plugins/projects/files/assets/js/files.js                                             |  33 ++-
    core/plugins/projects/files/assets/js/fileselector.js                                      |   2 +-
    core/plugins/projects/files/files.php                                                      |  25 +-
    core/plugins/projects/files/views/preview/tmpl/default.php                                 |   2 +-
    core/plugins/projects/files/views/selector/tmpl/default_selectform.php                     |   7 +-

#### [+] Projects Publications<a name="plg_projects_publications">

  - [x] 0a6e5a07e3 [fix] Ensure custom licenses are shown as completed
  - [x] e9dd49b54c [fix] jQuery fix

    core/plugins/projects/publications/assets/js/curation.js                                   |   2 +-
    core/plugins/projects/publications/views/draft/tmpl/license.php                            |  17 +-

#### [+] Publications Comments/Reviews<a name="plg_publications_comments">

  - [x] 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.

    core/plugins/publications/reviews/reviews.php                                              |   2 +-
    core/plugins/publications/reviews/views/browse/tmpl/_comment.php                           |   2 +-
    core/plugins/publications/reviews/views/browse/tmpl/default.php                            |   2 +-

### Template<a name="template">

#### [-] Groups<a name="tpl_bmc-groups">

    core/templates/kimera/html/com_groups/groups.css                                           |  25 +-
 
#### [+] Login<a name="tpl_bmc-login">

 - 1d6b99e60f [refactor] Login changed from com_users to  com_login com_users is rewritten to be a proxy for com_login. This is done to maintain backwards compatibility with old links that may still point to com_users.

    core/templates/kimera/html/{com_users => com_login}/login.css                              |   2 +-

#### [+] Less<a name="tpl_bmc-less">

 - 69aaebeb50 [fix] Fixes to improve accessibility
 - f98fa5e424 [maint] Updating copyright in template assets

---
    
    core/templates/kimera/less/_comments.less                                                  |  12 +
