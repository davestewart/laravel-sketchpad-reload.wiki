If your files aren't reloading, first check the [Settings](Custom-Config) page.

For initial setup:

- make sure you specify the correct host for your development setup
- reload the page when changing hosts
- make sure polling is **on** for VM setups
- look at the Development Tools console for messages 

For paths:

- ensure paths are root-relative, i.e. `app/Services` not `/app/Services`
- don't add wildcards (the module will do this for you) so `assets` not `assets/*.css`

For head content:

- scripts are run safely using jQuery; check the console for error messages
