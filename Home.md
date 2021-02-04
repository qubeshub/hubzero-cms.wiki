# Release Notes

## Next Release

**HubZero CMS Version**: 2.2 <br />
**ETA**: February 1, 2018
* **NEW**: [COM_TAGS] Focus areas implemented for Publications.
* **NEW**: [COM_PARTNERS] Added Partners component.
* **NEW**: [COM_PUBLICATIONS] Group owner added as organization in publication citation (displays with link to group).

# FAQ

## How to access component parameters

```php
// Component params
$params = Component::params('com_publications');
$address = $params->get('curatorreplyto');
```