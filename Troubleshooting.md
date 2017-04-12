If your files aren't reloading, first check the [settings](Custom-Config) page:

- make sure you specify the correct host for your development setup
- make sure polling is **on** for VM setups
- ensure your paths are root-relative, i.e. `app/Services` not `/app/Services`
- don't add wildcards (the module will do this for you) so `assets` not `assets/*.css`
- look at the Development Tools console for messages 

If the Node task isn't running, your files won't reload.