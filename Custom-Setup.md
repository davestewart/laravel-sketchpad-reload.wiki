If you want to install Sketchpad Reload to a custom folder or your `storage/` folder is non-standard, you'll need to configure the module so it knows where things are.

For this example, **we're going to install Sketchpad Reload in the custom Sketchpad installation folder** `sketchpad/`, and pretend the `storage/` folder is in a subfolder of the main install:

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

## Next steps

Once installed, you'll need to [configure](Configuration) the Sketchpad front end to hook into LiveReload.