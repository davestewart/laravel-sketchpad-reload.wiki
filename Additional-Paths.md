You may have noticed that the Sketchpad settings page allows you to configure **Additional paths** to watch.

![sketchpad-reload-settings](https://cloud.githubusercontent.com/assets/132681/24475693/b25c5314-14c8-11e7-9575-d434fa95594c.png)

These can trigger Sketchpad to reload when changes in related files are detected. 

For example, you might be working on some code which requires your application's `services` or `models`, and you need your development code to update with those changes when they change.

Simply add those folders as so:

    app/Services
    app/Models

Any changes to files in those folders will trigger Sketchpad to re-run any current controller methods you may be working on.

---
**Next**: [Troubleshooting](Troubleshooting)
