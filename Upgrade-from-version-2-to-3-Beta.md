This documentation will explain how to upgrade to the version 3 of auto-update

```bash
npm remove -g capgo
npm remove capacitor-updater

npm i @capgo/cli
npm i @capgo/capacitor-updater
```

Remove all your previous config to only let this:

```jsx
CapacitorUpdater: {
      autoUpdate: true,
},
```

⚠️ If you were using your own server, with `autoUpdateURL` it's more complicated, I will upgrade this guide soon for you.
Meanwhile, have a look at the new upload option `external` who allow you to send only the link of your zip, not the code in Capgo cloud.


All configuration become server side for auto-update, to give you more control on how you send an update to users.

That will allow us to revert, AB test, partial deploy or even deploy just to one user!
These settings are added back to the web interface:
- disable revert under native 
- disable update above major

⚠️ They will become true by default for all channel


This will also remove the need to update often the plugin, most update will be done server side, and you will get it without any change in your side.

⚠️ Reset when update become default, so if you prefer not to remove all download version when update from the store, do this:


```jsx
CapacitorUpdater: {
      autoUpdate: true,
			resetWhenUpdate: false,
},
```

For now only the first public channel is use, in the future public will change to something related to AB test, if more than one is set.