[HubZero's documentation](https://help.hubzero.org/documentation/22/webdevs/basics/requests)

Definition:
```php
/**
 * Get var
 * 
 * @param   string   $key      Request key
 * @param   mixed    $default  Default value
 * @param   string   $hash     Where the var should come from (POST, GET, FILES, COOKIE, METHOD)
 * @param   string   $type     Return type for the variable. [!] Deprecated. Joomla legacy support.
 * @param   string   $mask     Filter mask for the variable. [!] Deprecated. Joomla legacy support.
 * @return  integer  Request variable
 */
public function getVar($key, $default = null, $hash = 'input', $type = 'none', $mask = 0)
```

# An array

Server ([permalink](https://github.com/qubeshub/plg_publications_comments/blob/bc4af60a8f8ab8386ffcba5ede62d5b8a9919bc8/comments.php#L439))
```php
$comment = Request::getVar('comment', array(), 'post', 'none', 2);
```

Client ([permalink](https://github.com/qubeshub/plg_publications_comments/blob/bc4af60a8f8ab8386ffcba5ede62d5b8a9919bc8/views/view/tmpl/commentform.php#L51))
```html
<input type="hidden" name="comment[id]" value="..." />
<input type="hidden" name="comment[parent]" value="..." />
```



# A file

Server ([permalink](https://github.com/qubeshub/plg_publications_comments/blob/bc4af60a8f8ab8386ffcba5ede62d5b8a9919bc8/comments.php#L468))
```php
$upload = Request::getVar('comment_file', '', 'files', 'array');
```

Client ([permalink](https://github.com/qubeshub/plg_publications_comments/blob/bc4af60a8f8ab8386ffcba5ede62d5b8a9919bc8/views/view/tmpl/commentform.php#L70))
```html
<input type="file" name="comment_file" ... />
```