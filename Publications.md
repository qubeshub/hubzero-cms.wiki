# Logs

Publication logs are located in `app/site/publications/###/###/logs`. If you have the right access (member of group `access-content`), then you can access the logs.

On production, the `app` directory is in `/var/www/qubeshub`. Simply log in via `ssh` (for example `ssh su-mdlama@qubeshub.org`), change directory, and then view logs.

Other logs:
```
Drew, your privileges include "access-logs".  That's a group name that gives read access to most logs.  In a terminal, you should be able to do, without any sudo operation, something like:

grep publications/2546 /var/log/httpd/qubeshub-access.log

which will give you times and IP addresses.  You can also look into /var/log/httpd/daily and /var/log/httpd/imported.  In there you'll have to use zgrep instead of grep.
```

# Curation

Curation is organized in blocks and block elements.

## View (curation of a publication)

### Files

 1. `app/components/com_publications/site/views/curation/tmpl/view.php`
    
	```php
	$this->pub->_curationModel->setBlock($block->name, $blockId);
	$this->pub->_curationModel->parseBlock('curator');
	```
 2. `app/components/com_publications/models/blocks.php::renderBlock`
 	```php
	$block->display($pub, $manifest, $viewname, $blockId); // $block = app/components/com_publications/models/blocks/content.php
	```
 3. `app/components/com_publications/models/blocks/content.php::display`
 	```php
	// Output HTML
	$view = new \Hubzero\Component\View(
		array(
			'name'		=> 'curation',
			'layout'	=> 'block'
		)
	);
	
	$view->content 		= self::buildContent( $pub, $viewname, $status, $master );
	```
 4. `app/components/com_publications/models/blocks/content.php::buildContent`
    ```php
	$html  .= $elModel->drawElement(
						$element->name, $elementId, $element, $master,
						$pub, $status, $viewname, $o
			); // $elModel = Components\Publications\Models\BlockElements
	```
 5. `app/components/com_publications/models/blockelements.php::drawElement`
	```php
	$element->render($elementId, $manifest, $pub, $viewname, $status, $master, $order); // $element = Components\Publications\Models\BlockElement\Dataselector
	```
 6. `app/components/com_publications/models/blockelements/dataselector.php::render`
	```php
	$html = $this->drawItem(
					$elementid,
					$manifest,
					$pub,
					$status->elements->$elementid,
					$master,
					$viewname
				);
	```
 7. `app/components/com_publications/models/blockelements/dataselector.php::drawItem`
	```php
	$view = new \Hubzero\Plugin\View(
			array(
				'folder'  =>'projects',
				'element' =>'publications',
				'name'    =>'freeze',
				'layout'  =>'dataselector'
			)
		);
	```
 8. View: `app/plugins/projects/publications/views/freeze/tmpl/dataselector.php`
    ```php
	$modelAttach = new \Components\Publications\Models\Attachments($this->database);

	// Collect data
	$data = $modelAttach->buildDataObject(
		$this->type,
		$att,
		$this,
		$i
		);
	
	if ($data)
	{
		$i++;

		// Draw attachment
		echo $modelAttach->drawAttachment(
			$att->type,
			$data,
			$this->manifest->params->typeParams,
			$handler
		);
	}
	```
 9. `app/components/com_publications/models/attachments.php::buildDataObject`
	```php
	return $type->buildDataObject($attachment, $view, $ordering);
	```
10. `app/components/com_publications/models/attachments/file.php::buildDataObject`
    ```php
	$fpath = $this->getFilePath($att->path, $att->id, $configs, $att->params); // File path to publication directory
	$data->set('downloadUrl', Route::url($view->pub->link('serve') . '&el=' . $view->elementId . '&a=' . $att->id . '&download=1'));
	```
11. `app/components/com_publications/models/attachments.php::drawAttachment`
	```php
	return $type->drawAttachment($data, $typeParams, $handler); // $type = Components\Publications\Models\Attachments\File
	```
12. `app/components/com_publications/models/attachments/file.php::drawAttachment`
    ```php
	// Output HTML
	$view = new \Hubzero\Plugin\View(
		array(
			'folder'  =>'projects',
			'element' =>'publications',
			'name'    =>'attachments',
			'layout'  => $this->_name
		)
	);
	```
13. View: `app/plugins/projects/publications/views/attachments/tmpl/file.php`
    This is where the file action links are rendered.

# Master Types

Class: `\Components\Publications\Tables\MasterType`

Instance: `$mt = new \Components\Publications\Tables\MasterType($this->_database)`

Methods:
- `getTypes`: E.g. `$choices = $mt->getTypes('*', 1, 0, 'ordering', $this->model->config());`
  - This will get all contributable master types.
- `loadByOwnerGroup`: Loads master type by owner group id.

## Configuration

Default master type can be set in `app/components/com_publications/config.php`: `<field name="contribute_default" type="mastertype" default="files" label="COM_PUBLICATIONS_CONFIG_DEFAULT_CATDEFAULT" description="COM_PUBLICATIONS_CONFIG_DEFAULT_CATDEFAULT_DESC" />`



# Block Elements

Preserve project directory structure when transferring files to a publication?
- Yes, copy directory structure from project file repository
- No, do not copy directory structure. Append attachment ID to copied files to avoid name conflicts.
- No, do not copy directory structure. Append sequence number to copied files to avoid name conflicts.

Bundle multiple files?
- Yes, bundle multiple files in a zip. Include zip bundle(s) in archival package.
- No, serve multiple files individually. Add files individually in archival package.
- Yes, bundle multiple files in a zip. Add files individually in archival package.

# Focus Areas

Tags block controller: `app/components/com_publications/models/blocks/tags.php`

The `focusareas` block element manifest is coded in `getManifest` and `getElementManifest` in the tags block controller:
```
'elements' 			=> array(
    1 => array(
		'name' 		=> 'focusareas',
		'type' 		=> 'tags',
		'label'		=> 'Categories',
		'about'		=> 'Choose from these recommended tags:',
		'adminTips'	=> '',
		'params' 	=> array(
			'type'	=> 'alignment',
			'typeParams' => array(
				'view' => 'alignment'
			)
		)
	)
)
```
