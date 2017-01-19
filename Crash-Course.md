# Rundown
* All of your plugin classes will be namespaced with your **\VendorName\PackageName** prefix.
* The modern wordpress framework can be accessed using `$mwp = \Modern\Wordpress\Framework::instance();`
* Wordpress annotated methods on objects will only be attached to wordpress core when you do this:<br> `$mwp->attach( $objectInstance );`

## PHP Classes
When it's time to create a new class to put code in, simply add it to your plugin using the WP CLI like so:

```
$ wp mwp add-class myplugin-slug ClassName
```

This will create a namespaced class in the form of `\VendorName\PackageName\ClassName` which is located in the `/classes/ClassName.php` file of your plugin.

### Create an instance:
```php
$shinyNewObject = new \VendorName\PackageName\ClassName();
```
### Hook it into wordpress core:
*Only needed if you have one or more @Wordpress annotations in the class*
```php
$framework = \Modern\Wordpress\Framework::instance();
$framework->attach( $shinyNewObject );
```

## HTML Templating
Business logic should remain completely separate from HTML templates to allow them to be easily overridden by themes, and for easier management. MWP templates are stored in the `/templates` subfolder of your plugin. They can be organized into additional subfolders within the templates directory to better delineate between them.

### Create a new template from WP CLI:

```
$ wp mwp add-template myplugin-slug views/template-name
```
This will create a new html template in the templates directory named `/templates/views/template-name.php`. You can easily grab its contents in your plugin using:


### Get your template content:

```php
$template_content = $this->getPlugin()->getTemplateContent( 'views/template-name' );
```
> Classes created using the `$ mwp add-class` command line are automatically bootstrapped with a getPlugin()
> method that will give you easy access to your plugin instance. If you are working from a class that is
> not bootstrapped with the getPlugin() method, you can access your plugin instance by calling:
> `$plugin = \VendorName\PackageName\Plugin::instance();`


### Pass variables to your template:

If you want to pass some variables to your template to use, this will make the $varname variable available inside your template:

```php
$value = "Hello Dollie.";
$template_content = $this->getPlugin()->getTemplateContent( 'views/template-name', array( 'varname' => $value ) );
```

## Plugin Settings
Your plugin includes a bootstrapped settings class that you can use to easily add a new settings to your plugin. It's located at `/classes/Settings.php`.

### Add a new setting:
*Here we are adding a setting named 'setting1' using annotations.*
```php
/**
 * ...
 * @Wordpress\Options\Field( name="setting1", type="text", title="Setting 1", default="Hello Dollie." )
 */
class Settings extends \Modern\Wordpress\Plugin\Settings
```

### Use the setting in your code:

```php
// assuming your object has a getPlugin() method

$setting_value = $this->getPlugin()->getSetting( 'setting1' );

if ( $setting_value == 'Hello Dollie.' ) {
    /* Manually save a new setting */
    $this->getPlugin()->setSetting( 'setting1', 'Hello Dandy.' );
    $this->getPlugin()->getSettings()->saveSettings();
}
```

## Stylesheets and Scripts

### Create a new stylesheet or script from WP CLI:
```
$ wp mwp add-js myplugin-slug script-name
$ wp mwp add-css myplugin-slug stylesheet-name
```

This will create a new stylesheet located at `/assets/css/stylesheet-name.css` and a new javascript module located at `/assets/js/script-name.js`.

### Reference the stylesheet/script in your plugin:
> [Documentation](https://github.com/Miller-Media/modern-wordpress/wiki/@Annotations)

```php
class ClassName
{
    /**
     * @Wordpress\Stylesheet
     */
     public $myStyle = 'assets/css/stylesheet-name.css';

    /**
     * @Wordpress\Script( deps={"mwp"} )
     */
     public $myScript = 'assets/js/script-name.js';
    
    /**
     * ...
     */
     public function someFunc()
     {
        // use the stylesheet on this page
        $this->getPlugin()->useStyle( $this->myStyle );

        // use the script on this page, pass it some local variables
        $this->getPlugin()->useScript( $this->myScript, array(
            'setting1' => $this->getPlugin()->getSetting( 'setting1' ),
        ) );
     }
}
```
