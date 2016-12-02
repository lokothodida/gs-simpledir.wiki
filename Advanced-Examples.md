# Custom list of files in a directory

This can be put into a template component.

```php+html
<ul class="files">
<?php
$files = return_simpledir_results(array(
  'dirpath' => 'your/directory/',
));

foreach ($files['files] as $file) {
  echo '<li>' . $file['name'] . '</li>'
}
?>
</ul>
```