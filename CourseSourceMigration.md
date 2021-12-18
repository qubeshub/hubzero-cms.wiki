# Set up CourseSource on dev/prod

- [x] Pull in the following extensions (https://github.org/qubeshub/<extension>; :star: = new; :x: no updates)
  - [x] Components
    - [x] com_collections
    - [x] com_tags (**Run two migration files**)
    - [x] :x: com_fmns
    - [x] com_groups
    - [x] :x: com_partners
    - [x] com_publications (**Run two migration files**)
    - [x] com_support
  - [x] Modules
    - [x] :x: mod_mygroupsmini
    - [x] :x: mod_myprojectsmini
    - [x] :x: mod_partners
    - [x] :x: mod_showcase
    - [x] :star: mod_collect
  - [ ] Plugins
    - [x] :x: plg_content_qubesmacros
    - [x] :x: plg_groups_projects
    - [x] :x: plg_groups_usage
    - [x] :star: plg_groups_publications
    - [x] plg_projects_files
    - [x] plg_projects_publications
    - [x] plg_publications_comments
    - [x] plg_publications_forks
    - [x] :star: plg_publications_watch
    - [x] :star: plg_publications_versions
    - [x] :star: plg_publications_usage
    - [x] :star: plg_publications_supportingdocs
    - [x] :star: plg_publications_share
    - [x] :star: plg_publications_groups
    - [x] :star: plg_publications_feed
    - [x] :star: plg_publications_collections
    - [x] :star: plg_publications_citations
    - [x] :x: plg_system_menurouter
    - [x] plg_system_subnav
  - [x] Templates
    - [x] tpl_bmc
      - [x] Alias: bmc
  - [x] Libraries
    - [x] :star: lib_hubzero
      - [x] Alias: Qubeshub
      - [x] Git API Key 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
- [x] Create a group with `cn` equal to `coursesource` - note the group id (*dev: 2385*)
- [x] Switch the group to a supergroup in the administrator interface
  - [x] While you are in the admin interface, go to `Users -> Groups`, click on `Options`, choose the `Super Groups` tab, and make sure `Super Group Components` is set to `Yes`
  - [x] Turn off the group courses plugin by going to `Extensions -> Plug-in Manager`, for `- Select Type -` choose `groups`, and disable `Groups - Courses`
- [x] Create the supergroup database `sg_coursesource` and Electric Citizen `coursesource` database via the following steps:
  - [x] Go to the directory where the `Vagrantfile` is located and type `vagrant up` (if machine is down or not created) and then `vagrant ssh`.
  - [x] Run the command `mysql`
  - [x] At the `mysql` prompt, run ``GRANT CREATE, DROP ON `sg\_%`.* TO root@localhost;``
  - [x] At the `mysql` prompt, run ``CREATE DATABASE IF NOT EXISTS `sg_coursesource`;``
  - [x] At the `mysql` prompt, run ``CREATE DATABASE IF NOT EXISTS `coursesource`;``
  - [x] Type `exit` to leave `mysql`
  - [x] Put the file `coursesource_live_2021-01-20T05-00-00_UTC_database.sql` into the `public` directory
  - [x] At the ssh prompt, run `mysql -u root -p coursesource < coursesource_live_2021-01-20T05-00-00_UTC_database.sql`. It will ask you for a password - enter `root`.
  - [x] Type `exit` to leave ssh
- [x] Manually clean 5 articles (`coursesource.field_data_body WHERE bundle = "article" AND entity_id = ###`)
  - [x] Resource 1708 (. at end of JSON)
  - [x] Resource 1778 (&nbsp; at end of JSON)
  - [x] Resource 1797 (JSON embedded in existing paragraph text)
  - [x] Resource 1971 (Two JSON in one node)
- [x] Create a project in the CourseSource group entitled `coursesourceresources`
  - [x] Make the file and publication quota for the project 10GB each
- [x] Upload resources to `coursesourceresources` project
  - [x] First make sure upload limit is changed in `plg_projects_files` plugin
  - [x] 1500
  - [x] 1600
  - [x] 1700
  - [x] 1800
  - [x] 1900
  - [x] 2000
  - [x] 2100
- [x] Import and publish resources
  - [x] 1500
  - [x] 1600
  - [x] 1700+
    - [x] 10
    - [x] 20
    - [x] 30
    - [x] 40
    - [x] 50
    - [x] 60
    - [x] 70
    - [x] 80
    - [x] 90
    - [x] 100
    - [x] 110
    - [x] 120
    - [x] 130
    - [x] 140
    - [x] 150
    - [x] 160
    - [x] 170
    - [x] 180
    - [x] 190
- [x] Pull in supergroup GitLab code
  - [x] Change directory to `public/app/site/groups`
  - [x] Run the command `git clone https://gitlab.hubzero.org/<user>/coursesource.git <group id>`, where `<user>` is the gitlab user you are using, and `<group id>` is the coursesource group id
- [x] Run migration files for `coursesource` supergroup
  - [x] Go to the directory where the `Vagrantfile` is located and type `vagrant up` (if machine is down or not created) and then `vagrant ssh`.
  - [x] Type `cd /var/www/public`
  - [x] For updated `master` branch: Type `php muse migration -d=up -f`
  - [x] For `coursesource` supergroup: Type `php muse migration -r=app/site/groups/1003 -d=up -f`

# Set up CourseSource on vagrant box

- [ ] Create a group with `cn` equal to `coursesource` - note the group id
- [ ] Switch the group to a supergroup in the administrator interface
  - [ ] While you are in the admin interface, go to `Users -> Groups`, click on `Options`, choose the `Super Groups` tab, and make sure `Super Group Components` is set to `Yes`
  - [ ] Turn off the group courses plugin by going to `Extensions -> Plug-in Manager`, for `- Select Type -` choose `groups`, and disable `Groups - Courses`
- [ ] Create the supergroup database `sg_coursesource` and Electric Citizen `coursesource` database via the following steps:
  - [ ] Go to the directory where the `Vagrantfile` is located and type `vagrant up` (if machine is down or not created) and then `vagrant ssh`.
  - [ ] Run the command `mysql`
  - [ ] At the `mysql` prompt, run ``GRANT CREATE, DROP ON `sg\_%`.* TO root@localhost;``
  - [ ] At the `mysql` prompt, run ``CREATE DATABASE IF NOT EXISTS `sg_coursesource`;``
  - [ ] At the `mysql` prompt, run ``CREATE DATABASE IF NOT EXISTS `coursesource`;``
  - [ ] Type `exit` to leave `mysql`
  - [ ] Put the file `coursesource_live_2021-01-20T05-00-00_UTC_database.sql` into the `public` directory
  - [ ] At the ssh prompt, run `mysql -u root -p coursesource < coursesource_live_2021-01-20T05-00-00_UTC_database.sql`. It will ask you for a password - enter `root`.
  - [ ] Type `exit` to leave ssh
- [ ] Create the `config/db.php` file with the following:
```
<?php
return array(
    'driver' => 'pdo',
    'host' => 'localhost',
    'user' => 'root',
    'password' => 'root',
    'database' => 'sg_coursesource',
    'prefix'   => ''
);
```
- [ ] Create a project in the CourseSource group entitled `coursesourceresources`
  - [ ] Make the file and publication quota for the project 10GB each
- [ ] Make sure `Learning Materials` is available as a category
- [ ] Make sure `DOI Namespace Start` is set (bug - fix this!)
- [ ] Pull in supergroup GitLab code
  - [ ] Change directory to `public/app/site/groups`
  - [ ] Run the command `git clone https://gitlab.hubzero.org/<user>/coursesource.git <group id>`, where `<user>` is the gitlab user you are using, and `<group id>` is the coursesource group id
- [ ] Run migration files for `coursesource` supergroup
  - [ ] Go to the directory where the `Vagrantfile` is located and type `vagrant up` (if machine is down or not created) and then `vagrant ssh`.
  - [ ] Type `cd /var/www/public`
  - [ ] For updated `master` branch: Type `php muse migration -d=up -f`
  - [ ] For `coursesource` supergroup: Type `php muse migration -r=app/site/groups/1003 -d=up -f`