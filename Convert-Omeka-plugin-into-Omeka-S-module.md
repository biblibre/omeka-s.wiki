# Convert Omeka plugin into Omeka S module

Here are a few tips on how to convert a Omeka 2.x plugin into a Omeka S module

* [Directory structure](#directory-structure)
* [plugin.ini -> config/module.ini](#pluginini---configmoduleini)
* [Module.php](#modulephp)

## Directory structure

1. Create the directory structure

    ```
    mkdir asset
    mkdir config
    mkdir language
    mkdir -p src/Controller
    mkdir -p src/View/Helper
    mkdir view
    ```
2. Copy files from existing plugin

    ```
    cp $PLUGIN_PATH/controllers/* src/Controller
    cp $PLUGIN_PATH/languages/* language
    cp -r $PLUGIN_PATH/libraries/$PluginName/* src
    cp $PLUGIN_PATH/plugin.ini config/module.ini
    cp $PLUGIN_PATH/${PluginName}Plugin.php Module.php
    cp $PLUGIN_PATH/views/helpers/* src/View/Helper
    cp -r $PLUGIN_PATH/views/* view    # exclude helpers here
    ```
3. You're done moving files around. It's time to edit them!

## plugin.ini -> config/module.ini

They are very similar but some keys differ

1. Remove `[info]` line
2. Change `link` to `module_link`
3. Add `configurable = true` if your plugin is configurable (implements hooks `config_form` and `config`)
4. Valid keys at the moment are: `name`, `version`, `author`, `configurable`, `description`, `module_link`, `author_link`. You can remove the others (you can keep them if you prefer, it's harmless)

## config/module.config.php

You will need this file to declare your controllers, routes, view helpers, ...

Here's a simple example to start with

```php
<?php
return array(
    'controllers' => array(
        'invokables' => array(
            'MyModule\Controller\Index' => 'MyModule\Controller\IndexController',
        ),
    ),
    'controller_plugins' => array(
        'invokables' => array(
            'myControllerPlugin' => 'MyModule\Mvc\Controller\Plugin\MyControllerPlugin',
        )
    ),
    'router' => array(
        'routes' => array(
            'my_route' => array(
                'type' => 'segment',
                'options' => array(
                    'route' => '/mymodule/:id',
                    'constraints' => array(
                        'id' => '\d+',
                    ),
                    'defaults' => array(
                        '__NAMESPACE__' => 'MyModule\Controller',
                        'controller' => 'Index',
                        'action' => 'show',
                    ),
                ),
            ),
        ),
    ),
    'view_manager' => array(
        'template_path_stack' => array(
            OMEKA_PATH . '/modules/MyModule/view',
        ),
    ),
    'view_helpers' => array(
        'invokables' => array(
            'myViewHelper' => 'MyModule\View\Helper\MyViewHelper',
        ),
    ),
    'translator' => array(
        'translation_file_patterns' => array(
            array(
                'type' => 'gettext',
                'base_dir' => __DIR__ . '/../language',
                'pattern' => '%s.mo',
                'text_domain' => null,
            ),
        ),
    ),
);
```

You can find real examples at https://github.com/omeka-s-modules

## Module.php

Basically everything will change in this file, and this page won't cover all but here are a few things you will have to do first

1. Add `namespace MyModule;` at beginning of file
2. Add `use Omeka\Module\AbstractModule;` just below
3. Rename your plugin class into `Module` and make it extends `AbstractModule`
4. Remove protected variables `$_hooks` and `$_filters`
5. Rename a few hooks (you will have to change their signature and their content as well, it's not magic!)
  * `hookInstall` -> `install`
  * `hookUninstall` -> `uninstall`
  * `hookInitialize` -> `onBoostrap`
  * `hookUpgrade` -> `upgrade`
  * `hookConfigForm` -> `getConfigForm`
  * `hookConfig` -> `handleConfigForm`
6. Add this method

    ```php
    public function getConfig() {
        return include __DIR__ . '/config/module.config.php';
    }
    ```