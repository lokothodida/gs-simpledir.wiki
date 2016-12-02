# Display functions
* `get_simpledir_display($params = array())`: prints out a table of the contents of `$dirpath`.
  `$params` is an array with the following keys:
  * `dirpath`: same as `dirpath` above.
  * `urlpath`: same as `urlpath` above.
  * `ignore`: array of extensions to ignore, e.g. `array('php', 'htaccess')`
  * `key`: same as `key` above.
  * `columns`: same as above, but an array.
  * `order`: same as above.
  * `showfilter`: same as above.
  * `showinitial`: same as above.
  * `sortable`: same as above.
  * `LABEL_[NAME]` : same as above.

# Public functions
* `return_simpledir_display($params = array())`: returns a string of the table. Same arguments as `get_simpledir_display`
* `return_simpledir_results($params = array())` : returns an array of the contents of a given directory
  * `$params` is an array with the following parameters:
    * `dirpath`: same as `dirpath` above.
    * `urlpath`: same as `urlpath` above.
    * `ignore`: same as `ignore` above.
    * `order`: same as above.
  * Returned is an array with the following keys:
    * `subdirs` : array of subdirectories; each an associative array with keys `name`, `date`
    * `files`: array of files, each an associative array with keys `name`, `date`, `size`, `type`
    * `total`: total size of the files in this directory