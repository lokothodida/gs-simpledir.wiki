# Installation
* Unzip the file to your plugin directory.
* Navigate to the **Plugins** Tab, and select the **SimpleDir Settings** menu items.
* Complete the **Full Server Path to Directory** and the **Base URL for Directory** and save the settings to set the properties for all SimpleDir instances globally. Leave them empty to default to your `data/upload/` path.
* Optionally, add a comma separated list (no spaces) of the extensions to not display.

There is also a CSS file in the `simpledir` subdirectory that can be used as a template for styling the table.

# Basic usage
* Create a page and include `(% simpledir %)` on that page - this will be replaced with a table. The full list of parameters are given on the [API](API) page.

    ```
    (% simpledir %)
    ```
* Outside of pages, use the function `get_simpledir_display`.

    ```php
    <?php get_simpledir_display(); ?>
    ```

Both the placeholder and the function take the same list of parameters.

# Example
```
// Shows all files in /data/uploads/
(% simpledir key="subdir1" %)

// Shows all files in /data/uploads/images
(% simpledir key="subdir2" | dirpath="images/" | urlpath="images/" %)

// Shows all non-png files in data/uploads/
(% simpledir key="subdir3" | ignore="png" %)
```