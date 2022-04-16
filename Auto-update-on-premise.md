This documentation will explain how to run your own auto-update system.

## Server API

The server API should respond in JSON with this format, to the capacitor-updater plugin:

```json
{
"version": "1.2.3",
"url": "https://path_to_the_zip_file_of_the_code.com"
}
```

The plugin compares the version to his local one, if different it starts to download at the URL.

The zip should have `index.html` file at the root, or only one folder at the root with `index.html` inside