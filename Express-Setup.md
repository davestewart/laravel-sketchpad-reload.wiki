If you...
 
- have a standard Laravel setup
- your `node_modules` folder is (or would be) in your application's root
- you're running a standard Homestead or XAMPP install

...you can be up and running in under 30 seconds.

If you have any problems, see the [Custom Setup](Custom-Install) pages for a more detailed walkthrough.

## Install

From your application root, install the package:

    npm install sketchpad-reload --save

Next, create the task script:

    echo "require('sketchpad-reload')().watch()" > sketchpad.js

This will create a new file in your root folder called `sketchpad.js`.

## Configure

Now, load Sketchpad and configure the module from the [settings](https://github.com/davestewart/laravel-sketchpad/wiki/Settings) page:

![image](https://cloud.githubusercontent.com/assets/132681/24477868/9fb9b4e2-14d0-11e7-806a-a72472e6678d.png)

Choose "local" or "virtual" machine, depending on where you want to run the Node task from, which will save the required settings to disk.

Note that you'll need to reload the page when prompted.

## Run

Finally, run the installation from your application root (make sure to mirror your choice of local machine or VM based on the previous settings) by calling the `sketchpad.js` script like so:

    node sketchpad

You should see something like the following, indicating LiveReload is running and files are being watched:

![image](https://cloud.githubusercontent.com/assets/132681/25703990/bf9f08aa-30cf-11e7-9795-fe3b657de6bf.png)


---
**Next**: [Additional paths](Additional-Paths)

