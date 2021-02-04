Every view has access to an editor function

```php
/**
 * Display the editor area.
 *
 * @param   string   $name     The control name.
 * @param   string   $content  The contents of the text area.
 * @param   integer  $col      The number of columns for the textarea.
 * @param   integer  $row      The number of rows for the textarea.
 * @param   string   $id       An optional ID for the textarea (note: since 1.6). If not supplied the name is used.
 * @param   array    $params   Associative array of editor parameters.
 * @return  string
 */
$this->editor($fieldNameAttr, $this->escape($fieldValue), 35, 8, $fieldIdAttr, array('class' => 'minimal no-footer images macros'))
```

 `$this->editor` calls the `__invoke` function of the class `\Hubzero\View\Helper\Editor`

This function then calls the function `App::get('editor')->display()`.  Example:

```php
$editor = App::get('editor'); // new \Hubzero\Html\Editor('ckeditor');
echo $editor->display('pageversion[content]', $this->escape($content), '100%', '400', 0, 0, false, 'pagecontent', null, null, $config);
```

Most of the work is in setting the `$config` variable, which is what `\Hubzero\View\Helper\Editor::display()` does.
