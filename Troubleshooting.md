If your files aren't reloading, first check the [Settings](Custom-Config) page.

For general reloading:

- make sure you specify the correct host for your development setup
- make sure polling is **on** for VM setups
- ensure your paths are root-relative, i.e. `app/Services` not `/app/Services`
- look at the Development Tools console for messages 

For assets:

- don't add wildcards (the module will do this for you) so `assets` not `assets/*.css`
