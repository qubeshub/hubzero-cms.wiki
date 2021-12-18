# Release Notes

## Next Release

**HubZero CMS Version**: 2.2 <br />
**ETA**: February 1, 2018
* **NEW**: [COM_TAGS] Focus areas implemented for Publications.
* **NEW**: [COM_PARTNERS] Added Partners component.
* **NEW**: [COM_PUBLICATIONS] Group owner added as organization in publication citation (displays with link to group).

# FAQ

## How to fix permissions

Sometimes you will run into a permissions issue (e.g. files having the wrong owner). All CMS files should have owner `hubadmin`, while all project files in `/srv/<hubname>/projects` should have owner `apache`. To fix any permissions issue you maybe be having, ssh into the hub and run the following:

```
sudo su - hubadmin
sudo /usr/share/adm/scripts/check_group_access_php.py
```

## How to access component parameters

```php
// Component params
$params = Component::params('com_publications');
$address = $params->get('curatorreplyto');
```