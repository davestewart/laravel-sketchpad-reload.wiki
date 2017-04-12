You may have noticed that the Sketchpad settings page allows you to configure **Additional paths** to watch.

These can trigger Sketchpad to reload when changes in related files are detected. 

For example, you might be working on some code which requires your application's `services` or `models`, and you need your development code to update with those changes when they change.

Simply add those folders as so:

    app/Services
    app/Models

Any changes to files in those folders will trigger Sketchpad to re-run any current controller methods you may be working on.

---
**Next**: [Troubleshooting](Troubleshooting)
