Tags are separated into two types: *keywords* and *focus areas*. *Focus areas* are a controlled vocabulary (i.e. ontology/taxonomy), whereas keywords are free tags that users can create and assign to objects. The models for both keywords and focus areas are located in the tags component:

 - `com_tags/models/tag.php::Tag` (Tag model object)
 - `com_tags/models/focusarea.php::FocusArea` (Focus Area model object)
 - `com_tags/models/cloud.php::Cloud` (Cloud model object used for linking objects to tags using the `jos_tags_object` table)

Keywords correspond directly to a tag in the tag table (`jos_tags`), whereas focus areas exist in a separate table (`jos_focus_areas`) and have a one-to-one relationship with tags (`jos_tags`). 

# When an object is tagged, where is the association stored?

Tags associated with objects (i.e. publications, groups, collections, etc) are stored in the `jos_tags_object` table, with the Cloud class being the associated model object (see above). 

(Old text: Note that if an object has been tagged from a controlled focus area vocabulary, the associated focus area tag id is stored in the `jos_tags_object` table.)

# How do you associate a focus area with an object?

In order for the system to know to offer a focus area to a user for an object, the association has to be stored in the `jos_focus_areas_object` table. This table includes the following variables:

 - Object id (`objectid`)
 - Focus area id (`faid`)
 - Object table (`tbl`): For example, a value of `publication_master_types` matches `objectid` to `id` in the `jos_publication_master_types` table.
 - Ordering (`ordering`): Given a fixed (`objectid`, `tbl`) relationship, the ordering will give the unique order of the particular focus area `faid` in the collection of all focus areas associated with this tuple.
 - Settings: There are two settings associated with a particular focus area instance.
   - Mandatory/optional (`mandatory_depth`): Is the focus area mandatory, and if so, to what depth? (i.e. mandatory until depth)
     - Optional -> `mandatory_depth == null || mandatory_depth == 0`
     - Mandatory -> `mandatory_depth != null && mandatory_depth == 1`
     - Mandatory until depth -> `mandatory_depth != null && mandatory_depth >= 2`
   - Multiple depth (`multiple_depth`): Use radio buttons (i.e. single value only) until this depth (i.e. minimum depth to begin checkboxes)
     - Checkboxes -> `multiple_depth == 0`
     - Radio until depth -> `multiple_depth >= 1`

# How to get associated tags for an object.

We'll use publications as an example.

Note that `PubCloud` is the class in `com_publications\models\cloud.php`.

Assuming: `$cloud = new PubCloud($vid)`
- Keywords:
  - HTML: `$cloud->render('html', array('type' => 'keywords'))`
  - String: `$cloud->render('string', array('type' => 'keywords'))`
  - String for editing: `$cloud->render('string', array('type' => 'keywords', 'for' => 'ckeditor'))`
  - Array (`tag`): `$cloud->render('list', array('type' => 'keywords'))`
  - Array (`raw_tag`): `$cloud->render('list', array('type' => 'keywords', 'key' => 'raw_tag'))`
- Focus areas:
  - HTML: `$cloud->render('html', array('type' => 'focusareas'))`
  - String: `$cloud->render('string', array('type' => 'focusareas'))`
  - Array: `$cloud->render('list', array('type' => 'focusareas'))`

## Details of what happens on call

Keywords:
 - Function: `com_publications/helpers/html::showKeywords`
   - Function call: `$cloud = (new PubCloud($publication->version->get('id')))->render('html', array('type' => 'keywords'));`
     - Function: `com_publications/models/cloud::render`
       - Arguments: 
         - `$filters['type']` is set to `keywords`
         - `$rtrn` is set to `html` (default)
         - `$clear` is set to `false` (default; use cached data)
       - **Get keywords** - function call: `$tags = $this->tags('list', $filters, $clear);`
         - Function: `com_tags/models/cloud::tags`
       - **Load publication keywords view** - function call: `$this->_cache['tags.' . $layout] = $view->loadTemplate();`, where `$layout` is `keywords`.
         - View: `com_publications/site/views/tags/tmpl/_keywords.php`

Focus areas:
 - Function: `com_publications/helpers/html::showFocusAreas`
   - Function call: `$cloud = (new PubCloud($publication->version->get('id')))->render('html', array('type' => 'focusareas'));`
     - Function: `com_publications/models/cloud::render`
       - Arguments:
         - `$filters['type']` is set to `focusareas`
         - `$rtrn` is set to `html` (default)
         - `$clear` is set to `false` (default; use cached data)
       - **Get focus areas** - function call: `$tags = $this->tags('list', $filters, $clear);` (`$filters` contains the flag to return focus areas)
         - Function: `com_tags/models/cloud::tags`
       - **Load publication focus areas view** - function call: `$this->_cache['tags.cloud.' . $type] = $view->loadTemplate();`, where `$type` is `focusareas`.
         - View: `com_publications/site/views/tags/tmpl/_focusareas.php`
           - Function call: `$fas = \Components\Tags\Models\FocusArea::fromTags($this->tags);`
           - Function call: `$roots = $fas->parents(true); // Get root FAs`
           - Loop over relevant focus areas (`$roots`) and call: `$root->render('view', array('selected' => $fas));`
             - Function: `com_tags/models/focusarea::render`
               - First, finds subset of `selected` consisting of children of current focus area id (if `selected` doesn't exist, return ALL children)
               - Second, return view three separate times:
                 - Stages: Before, during, and after
                 - Function call: `$html .= $view->loadTemplate();`
                   - View: `com_tags/site/views/tags/tmpl/_focusarea` (can override this by setting `view` to something different)
                     - Function call (if stage = during): `$this->child->render('view', $this->props);` (`props` is the array with selected elements)

# What are the different ways to render focus areas?

The `render` method can be called with the following first argument:
- `search`; Output: Array of `parent.child` strings.
- `select`; Output: HTML of focus area for editing/selecting on submission.
- `view`; Output: HTML of focus area for viewing in record.
- `flat`; Output: Array of objects with fields `id`, `name` (`label` in database), `subtitle` (`about` in database), and `parent`.
- `filter`; Output: HTML of focus area for filtering on searching & browsing.

# Deleting relationships controller in tags component

## First delete all associations that have tags as the table

```sql
DELETE FROM `jos_tags_object` WHERE `tbl` = 'tags';
```

## Second, delete all assocations for CourseSource and SIMIODE

```sql
DELETE FROM `jos_tags_object` WHERE `tbl` LIKE '%sg_coursesource%'
DELETE FROM `jos_tags_object` WHERE `tbl` LIKE '%sg_simiode%'
```