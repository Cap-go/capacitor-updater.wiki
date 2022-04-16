It allows developers to use capacitor-updater with auto-update mode link to Capgo channel or equivalent.

## Install

```bash
npm install capacitor-updater
npx cap sync
```

## Intro

The recommended usage is to use our current **free** update server,

you can register there

[](https://capgo.app)

The server is super simple but allow you to manage channel and version.

<aside>
💡 Documentation for self-host server will come, current focus is on Cloud solution

</aside>

### Config

Follow the documentation to upload your first version to the server here:

[Capgo CLI](https://doc.capgo.app/Capgo-CLI-f5919f0578cf4643ac0a20f3a7718b57)

Get in the app, Capgo your link.

After install capacitor-updater to your project, add this to your config:

```tsx
// capacitor.config.json
{
	"appId": "**.***.**",
	"appName": "Name",
	"plugins": {
		"CapacitorUpdater": {
			"autoUpdateUrl": "https://capgo.app/api/latest?appid=**.****.***&channel=dev"
		}
	}
}
```

`autoUpdateUrl` should be set with your own link

### Validate version

When auto-update is setup you have to send signal from JS that your app is alive

This can be done by calling within your app `notifyAppReady`.

Do it as soon as possible.

```tsx
CapacitorUpdater.notifyAppReady()
```

### User flow

- When User open app, it calls server to check for update, if found it download in background.
- When user leave the app, new version is set as active
- When user open again, he sees new app
    - If `notifyAppReady()` is call, when user leave, past version is delete.
    - If not call, when user leave, version is reset to past one and marked as invalid.
- User Continue normal flow until next update process

### Dev flow

When you develop, be sure to remove `autoUpdateUrl` from your config. Otherwise, you will not see your change.
If you forget to do so, remove it and remove the app before building. Otherwise, you will stay stuck on the downloaded code.

 To upload version at each commit setup CI/CD with this guide

[Automatic build and release with Github actions](https://capgo.app/blog/automatic-build-and-release-with-github-actions)

## Advanced settings

To have more control over auto-update system, I added 2 settings to allow you:

- `disableAutoUpdateUnderNative`: Disallow the app to self downgrade under the native app version
- `disableAutoUpdateBreaking`: Disallow the app to self upgrade to a major
- `resetWhenUpdate` : When store update happen, force reset to native version

To configure the plugin, use these settings:

```tsx
// capacitor.config.json
{
	"appId": "**.***.**",
	"appName": "Name",
	"plugins": {
		"CapacitorUpdater": {
			"autoUpdateUrl": "https://capgo.app/api/latest?appid=**.****.***&channel=dev",
			"disableAutoUpdateUnderNative": true,
			"disableAutoUpdateBreaking": true,
			"resetWhenUpdate": true
		}
	}
}
```

### Major Available event

When `disableAutoUpdateBreaking` is true, you can listen to event to know when app refuse to do major braking update.

```jsx
import { CapacitorUpdater } from 'capacitor-updater';

CapacitorUpdater.addListener('majorAvailable', (info: any) => {
  console.log('majorAvailable was fired', info.version);
});
```