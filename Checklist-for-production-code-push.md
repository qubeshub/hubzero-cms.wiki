# Checklist for production code push

## Install and activate new extensions

These should be automatically installed with migration files.  Double-check to make sure they are active, however.

* [ ] **Component**: Partners (`com_partners`)
* [ ] **Template**: `BMC` --_**ACTIVATE**_--
* [ ] **Plugin**: `System - Subnav` (main menu aliases for parent item)

  Component Mappings:
  ```
  com_collections,2018-01-19-16-05-43
  com_groups,2018-01-19-16-55-03
  com_partners,2018-01-19-16-55-03
  ```
  URL Mappings:
  ```
  software,2018-01-19-16-05-43
  ```
* [ ] **Module**: QUBES Partners (`mod_partners`) --_**INSTANTIATE BELOW**_--
* [ ] **Module**: Showcase (`mod_showcase`) --_**INSTANTIATE BELOW**_--

## Create/Edit article pages

* [ ] Home (_home_) --**_NEW_**--
* [ ] Software (_software_) --**_EDIT_**--
* [ ] Community (_community_) --**_NEW_**--
* [ ] Faculty Mentoring Networks (_fmns_) --**_EDIT_**--
* [ ] Our Services (_services_) --**_NEW_**--
* [ ] News & Activities (_news_) --**_NEW_**--
* [ ] Copyright Infringement (_dmcapolicy_) --**_NEW_**--

## Create Menus

### Default menu items

- Make sure `Article Options -> Show Title` is set to `Hide`.
- `Articles >> Single Article` link to the article with the same alias
- **FORMAT** Name (_alias_): Menu Item Type


* [ ] Home (_home_): `Articles >> Single Article` (**_DEFAULT_**)
* [ ] Resources (_resources_): `Resources >> Intro`
  - [ ] Collections (_collections_): `Collections >> Posts`
  - [ ] Software (_software_): `Articles >> Single Article`
* [ ] Community (_community_): `Articles >> Single Article`
  - [ ] Groups (_groups_): `Groups >> Intro`
  - [ ] Faculty Mentoring Networks (_fmns_): `Articles >> Single Article`
  - [ ] Partners (_partners_): `Partners >> Browse`
- [ ] Our Services (_services_): `Articles >> Single Article`

### Main Menu menu items

These are ALL menu item aliases to items in the default menu

* [ ] Resources: `Default >> Resources`
  - [ ] Resources: `Default >> Resources`
  - [ ] Collections: `Default >> Collections`
  - [ ] Software: `Default >> Software`
- [ ] Community: `Default >> Community`
  - [ ] Community: `Default >> Community`
  - [ ] Groups: `Default >> Groups`
  - [ ] Faculty Mentoring Networks: `Default >> Faculty Mentoring Networks`
  - [ ] Partners: `Default >> Partners`
- [ ] Services: `Default >> Our Services`
  - [ ] Our Services: `Default >> Our Services`

### News & Activities menu items

- `Articles >> Single Article` link to the article with the same alias
- **FORMAT** Name (_alias_): Menu Item Type

* [ ] News (_news_): `Articles >> Single Article`
  - [ ] Blog (_blog_): `Blog >> Archive`
  - [ ] Newsletters (_newsletter_): `Newsletter >> Default`
  - [ ] Events (_events_): `Events >> Browse`

## Upload and feature content

See [list in UX QUBES document](https://docs.google.com/document/d/1EhwrNZsfaxSd1X26MZ3gN8lXzr2Z2UGQfhIn1IMO2LQ/edit#heading=h.s3sm6ul684sh) for items to feature.

* [ ] (**Billboard Collection**) QUBES Blog
* [ ] (**Billboard Collection**) QUBES featured
* [ ] (**Billboard Collection**) Front Page Community
* [ ] (**Feature**) Publications
* [ ] (**Feature**) Communities
- [ ] (**Add**) Partners

## Create Showcases

* [ ] Showcase Resources - Homepage
  * Position: `mainPageLeftResource`
  * Module class: `-left`
  * Auto-tag dynamic content? **Yes**
  * Item Specifications:
  ```
  3,regular,dynamic,recent,publications
  ```
* [ ] Showcase Community Feature
  * Position: `communityFeature`
  * Module class: `-feature`
  * Auto-tag dynamic content? **Yes**
  * Item Specifications:
  ```
  1,big,static,indexed,Front Page Community,3,workshop;#
  1,horizontal,static,indexed,Front Page Community,1,fmn;#
  1,flex,static,indexed,Front Page Community,2,blog;#
  3,regular,dynamic,random,partners
  1,regular,dynamic,indexed,groups,1008
  1,horizontal,static,indexed,Front Page Community,0,newsletter;#
  ```
* [ ] Showcase - Community FMN
  * Position: `communityFmn`
  * Module class: `-fmn`
  * Auto-tag dynamic content? **Yes**
  * Item Specifications:
  ```
  4,regular,static,random,Front Page Community,fmn;#
  ```
* [ ] Showcase Community - Workshops & Meetings
  * Position: `communityWorkshops`
  * Module class: `-workshops`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  3,regular,static,indexed,Front Page Community,5;4;3,workshops & meetings;#
  ```
* [ ] Showcase Community - Project Sites
  * Position: `communitySites`
  * Module class: `-sites`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  1,regular,dynamic,indexed,groups,1208;1642;1574
  ```
* [ ] Showcase - Services Community Building
  * Position: `servicesCommunity`
  * Module class: `-community`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  1,regular,dynamic,indexed,groups,1208;1642;1574
  ```
* [ ] Showcase - Services FMN
  * Position: `servicesFmn`
  * Module class: `-runFmn`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  1,big,static,indexed,Front Page Community,5,fmn;#
  ```
* [ ] Showcase Resources
  * Position: `resourcesFeature`
  * Module class: `-feature`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  6,regular,dynamic,recent,publications
  ```
* [ ] Showcase - Resources FMN Products
  * Position: `resourcesFmn`
  * Module class: `-fmn`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  3,regular,dynamic,random,publications
  ```
* [ ] Showcase Resources - Partner Products
  * Position: `resourcesPartner`
  * Menu: Default
  * Page: Resources
  * Module class: `-partner`
  * Auto-tag dynamic content? No
  * Item Specifications:
  ```
  3,regular,dynamic,random,publications
  ```
* [ ] Showcase - News & Activities
  * Position: `newsCenter`
  * Menu: News & Activities
  * Page: News & Activities
  * Module class: `-news`
  * Auto-tag dynamic content? **No**
  * Item Specifications:
  ```
  1,big,static,indexed,QUBES Blog,0,blog
  1,horizontal,static,indexed,QUBES featured,10,event
  1,regular,static,indexed,QUBES Blog,1,blog
  1,horizontal,static,indexed,QUBES featured,5,upcoming
  1,big,static,indexed,QUBES featured,8,happening now
  2,regular,static,indexed,QUBES featured,4,apply now
  1,big,static,indexed,QUBES Blog,3,blog
  1,horizontal,static,indexed,QUBES featured,7,qubes near you
  2,regular,static,indexed,QUBES featured,9,new
  ```

## Create/Edit other modules

* [ ] Front Page Partners
 * Module: `QUBES Partners`
 * Menu: Default
 * Page: Home
 * Position: `mainPageLeft`
 * Module class: ``
 * \# to display: 5
 * Show only featured partners? **Yes**
* [ ] Newsletter Sign Up
 * Module: `mod_newsletter`
 * Menu: On all pages
 * Position: `news`
 * Mailing List: QUBES Hub Newsletter
* [ ] News & Activities
 * Module: `mod_menu`
 * Menu: Only on the pages selected
 * Pages: All News & Activities pages
 * Position: `left`
 * Select Menu: News
* [ ] Hub Footer (_See below for content_)

## Hub Footer Content

```
<div class="grid cf" id="ancillary">
<div class="col span-third">
<h4><a href="/resources">Resources</a></h4>

<ul>
	<li><a href="/resources">Resources</a></li>
	<li><a href="/resources/collections">Collections</a></li>
	<li><a href="/resources/software">Software</a></li>
</ul>

<p>&nbsp;</p>

<h4><a href="/community">Community</a></h4>

<ul>
	<li><a href="/community">Community</a></li>
	<li><a href="/community/groups">Groups</a></li>
	<li><a href="/community/fmns">Faculty Mentoring Networks</a></li>
	<li><a href="/community/partners">Partners</a></li>
</ul>
</div>

<div class="col span-third">
<h4><a href="/services">Services</a></h4>

<ul>
	<li><a href="/services">Our Services</a></li>
</ul>

<p>&nbsp;</p>

<h4><a href="/news">News &amp; Activities</a></h4>

<ul>
	<li><a href="/news/blog">Blog</a></li>
	<li><a href="/news/newsletter">Newsletter</a></li>
	<li><a href="/news/events">Events</a></li>
</ul>
</div>

<div class="col span-third omega">
<h4><a href="/about">About</a></h4>

<ul>
	<li><a href="/about">About Us</a></li>
	<li><a href="/about/team">The Team</a></li>
	<li><a href="/about/partners">Our Partners</a></li>
	<li><a href="/about/contact">Contact Us</a></li>
	<li><a href="/about/citations">Citations</a></li>
	<li><a href="/about/usage">Metrics</a></li>
</ul>

<p>&nbsp;</p>

<h4><a href="/feedback">Help</a></h4>

<ul>
	<li><a href="/login/remind">Forgot username?</a></li>
	<li><a href="/login/reset">Lost password?</a></li>
	<li><a href="/kb">Knowledge Base</a></li>
	<li><a href="/support/ticket/new">Report a Problem</a></li>
</ul>
</div>
</div>
```
