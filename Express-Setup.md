If you...
 
- have a standard Laravel setup
- your `node_modules` folder is (or would be) in your application's root
- you're running a standard Homestead or XAMPP install

...you can be up and running in under 30 seconds.

## Install

From your application root, install the package and and create the task script:

    npm install sketchpad-reload --save
    echo "require('sketchpad-reload')().watch()" > sketchpad.js

This will create a new file in your root folder called `sketchpad.js`.

## Configure

Now, load Sketchpad and configure the module from the [settings](https://github.com/davestewart/laravel-sketchpad/wiki/Settings) page:

![image](https://cloud.githubusercontent.com/assets/132681/24477868/9fb9b4e2-14d0-11e7-806a-a72472e6678d.png)

Choose "local" or "virtual" machine as required, which will save the required settings to disk.

## Run

Finally, run the installation from your application root by calling the `sketchpad.js` script like so:

    node sketchpad

You should see something like the following, indicating LiveReload is running and files are being watched:

![image](https://cloud.githubusercontent.com/assets/132681/24477964/fcd25a62-14d0-11e7-9993-c98408873e7e.png)

## Troubleshooting

If you have any problems, see the [Custom Setup](Custom-Install) pages for more detailed information.

---
**Next**: [Additional paths](Additional-Paths)

