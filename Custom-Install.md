If you want to install Sketchpad Reload to a custom folder or your `storage/` folder is non-standard, you'll need to configure the module so it knows where things are.

For this example, we're going to:

- install Sketchpad Reload in the custom Sketchpad installation folder `sketchpad/`
- pretend the `storage/` folder is in a subfolder of the main install:

```
+- myawesomesite.dev
    +- app
    +- ...
    +- sketchpad     <- sketchpad installation folder
    +- support
    |   +- storage   <- storage folder
    +- ...
```

## Install

First, install the module in the `sketchpad/` folder:

    cd sketchpad
    npm install sketchpad-reload

Now, create a new, default task script...

    touch sketchpad.js
    
...and copy this code to it:

    require('sketchpad-reload')
        .init('../', 'support/storage')
        .watch()

In the above snippet, `init()`'s first and second arguments pass the location of:

- the Laravel root folder (relative or absolute to the module)
- the Laravel storage folder (relative to the Laravel root)

**You should edit these parameters as required for your setup.**

---
**Next**: [Configure](Custom-Config)
