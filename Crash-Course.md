# Rundown
* All of your plugin classes will be namespaced with your **\VendorName\PackageName** prefix.

## HTML Templating
Business logic should remain completely separate from HTML templates to allow them to be easily overridden by themes, and for easier management. MWP templates are stored in the `/templates` subfolder of your plugin. They can be organized into additional subfolders within the templates directory to better delineate between them.
**Create a new template from WP CLI**
```
$ wp mwp add-template myplugin-slug views/template-name
```
This will create a new html template in the templates directory named `/templates/views/template-name.php`. You can easily grab its contents in your plugin using:
```
// classes created using the mwp add-class command line are automatically bootstrapped with a getPlugin()
// method that will give you easy access to your plugin instance. If you are working from a class that is
// not bootstrapped with the getPlugin() method, you can access your plugin instance by calling:
// \VendorName\PackageName\Plugin::instance()

$template_content = $
```