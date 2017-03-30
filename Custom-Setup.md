If you want to install Sketchpad Reload to a custom folder or your `storage/` folder is non-standard, you'll need to configure the module so it knows where things are.

For this example, we're going to install Sketchpad Reload in the custom Sketchpad installation folder `sketchpad/`, and pretend the `storage/` folder is in a subfolder of the main install:

    +- myawesomesite.dev
        +- app
        +- ...
        +- sketchpad     <- sketchpad installation folder
        +- support
        |   +- storage   <- storage folder
        +- ...

## Install

First, install the module in the `sketchpad/` folder:

    cd sketchpad
    npm install sketchpad-reload

Now, create a new, default task script...

    touch index.js
    
...and copy this code to it:

    var sketchpad = require('sketchpad-reload')
    var server = sketchpad('../', 'support/storage')
    server.watch()

In the above snippet, see how the the first and second arguments to the `sketchpad()` function tell it the location of:

- the Laravel root folder (relative or absolute to the module)
- the Laravel storage folder (relative to the Laravel root)

**You should edit these parameters as required for your setup.**


## Configure

With the module installed and the task script created, load Sketchpad and configure the module from the [settings](https://github.com/davestewart/laravel-sketchpad/wiki/Settings) page:

![sketchpad-reload-settings](https://cloud.githubusercontent.com/assets/132681/24475693/b25c5314-14c8-11e7-9575-d434fa95594c.png)


Configuration depends primarily on:
 
1. how you're **hosting** the site you're running Sketchpad on
2. whether you run the task script from the **local** or **virtual** machine

### Setup options

There are 3 presets to choose from which work with a Laravel Homestead, localhost, or custom configuration.

**No reloading** disables all LiveReload integration from Sketchpad.

**Run from local machine** configures these options:

    host        : "localhost"
    usePolling  : false


**Run from virtual machine** configures these options:

    host        : <your configured hostname>
    usePolling  : true


**Custom** allows you to configure the options how you like:

    host        : "myawesomesite.dev"
    usePolling  : false // set to true for VM setups!

All configuration options will be passed to the Node [LiveReload](https://github.com/livereload/livereload-js) instance.


### Run

You should now be able to run Sketchpad Reload from the root of your app:

    cd ..
    node sketchpad

Note that there is no need for `.js` this time, as we're asking node to run the default script in the `sketchpad` folder.

If subsequent changes in your Sketchpad files don't appear to reload, you can come back to the settings page and make additional changes. The Sketchpad Reload module will **automatically reload** when it detects changes in the LiveReload setup.