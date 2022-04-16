This documentation will explain how to run your own auto-update server.

## Configuration

You have to configure the plugin to use your own URL like that:
```json
{
	"plugins": {
		"CapacitorUpdater": {
                        "autoUpdate": true,
			"autoUpdateUrl": "https://YOURURL",
                        "statsUrl": "https://YOURURLFORSTATS",
		}
	}
}
```

## Server API

The plugin will call the API each time the app is open your URL with these headers:
```json
{
            "cap_platform": "ios" | "android",
            "cap_device_id": "UNIQUE_DEVICE_ID",
            "cap_app_id": "APPID_FROM_CAPACITOR_CONFIG",
            "cap_version_build": "VERSION_NUMBER_FROM_STORE",
            "cap_plugin_version":"PLUGIN_VERSION,
            "cap_version_name": "LAST_DOWNLOADER_VERSION" || "builtin"
}
```
The server API should respond, in JSON, to the capacitor-updater plugin.
with this data if update is necessary:
```json
{
"version": "1.2.3",
"url": "https://path_to_the_zip_file_of_the_code.com"
}
```

The plugin compares the version returned to his local one, if different it starts to download at the URL.

If you add "message" key, the version will not be set and the message will be display in logs instead.

The zip should have `index.html` file at the root, or only one folder at the root with `index.html` inside