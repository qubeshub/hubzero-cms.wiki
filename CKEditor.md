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

# Math equations

## Installing necessary binaries

```
$ ssh su-mdlama@qubeshub.org
$ sudo apt-get install dvipng
$ sudo apt-get install texlive-full
```

How the code works:

 1. CKEditor plugin: 
    1. `core/plugins/editors/ckeditor/assets/plugins/hubzeroequation/plugin.js`
    2. `core/plugins/editors/ckeditor/assets/plugins/hubzeroequation/dialogs/equation.js`
 2. API task that is called to render math (i.e. convert from LaTeX to PNG):
    1. `core/components/com_resources/api/controllers/entriesv1_1.php::renderlatexTask`

For future: 
 1. Use `pandoc` with `--mathml` flag to convert from LaTeX to MathML.
 2. Just use MathJax.
