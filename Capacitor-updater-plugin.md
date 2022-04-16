## Install

```bash
npm install capacitor-updater
npx cap sync
```

# Plugin usage

Download app update from URL and install it.

Then reload the view when user is away.

You can list the version and manage it with the command below.

```tsx
  import { CapacitorUpdater } from 'capacitor-updater'
  import { SplashScreen } from '@capacitor/splash-screen'
  import { App } from '@capacitor/app'

	let data = {version: ""}
  App.addListener('appStateChange', async(state) => {
      if (state.isActive) {
        // Do the download during user active app time to prevent failed download
        data = await CapacitorUpdater.download({
        url: 'https://github.com/Cap-go/demo-app/releases/download/0.0.2/dist.zip',
        })
      }
      if (!state.isActive && data.version !== "") {
        // Do the switch when user leave app
        SplashScreen.show()
        try {
          await CapacitorUpdater.set(data)
        } catch (err) {
          console.log(err)
          SplashScreen.hide() // in case the set fail, otherwise the new app will have to hide it
        }
      }
  })

  // or do it when click on button
  const updateNow = async () => {
    const version = await CapacitorUpdater.download({
      url: 'https://github.com/Cap-go/demo-app/releases/download/0.0.2/dist.zip',
    })
    // show the splashscreen to let the update happen
    SplashScreen.show()
    await CapacitorUpdater.set(version)
    SplashScreen.hide() // in case the set fail, otherwise the new app will have to hide it
  }
```

⚠️ *Be extra careful when you update manually.* If you send a broken update, the app will crash until the user uninstall it.
To fix that, use auto-update.

 
⛔ The Live Update feature only works on HTML, CSS, JS changes, if you update native code, you must resubmit to the app store.


## **API**

- `download(...)`
- `set(...)`
- `delete(...)`
- `list()`
- `reset()`
- `current()`
- `reload()`
- `versionName()`
- `notifyAppReady()`

### **download(...)**

`download(options: { url: string; }) => Promise<{ version: string; }>`

download new version from URL, it should be a zip file, with files inside or with a unique folder inside with all your files

  ⛔ If the download folder in not as it should (multiple folder or hidden or no index.html)
  The download will silently fail, and you will refuse to set the version.
  It will be improved in the future to explicitly fail

 ⛔ URL should start with HTTPS.
 If you need HTTP, you need to configure your app for unsecure connection.
 ⇒ don’t do that  in production app

For android: 
 [how-to-allow-all-network-connection-types-http-and-https-in-android-9-pie](https://stackoverflow.com/questions/51902629/how-to-allow-all-network-connection-types-http-and-https-in-android-9-pie)

For IOS: [how-do-i-load-an-http-url-with-app-transport-security-enabled-in-ios-9](https://stackoverflow.com/questions/30731785/how-do-i-load-an-http-url-with-app-transport-security-enabled-in-ios-9)



| Param | Type |  |
| --- | --- | --- |
| options | { url: string; } |  |

**Returns:** `Promise<{ version: string; }>`

---

### **set(...)**

`set(options: { version: string; versionName?: string; }) => Promise<void>`

<aside>
💡 On iOS, Apple don't allow you to show a message when the app is updated, so you can't show a progress bar.

</aside>

Set version as current version, set will return error if there are no index.html file inside the version folder, versionName is optional, and it's a custom value who will be saved for you

| Param | Type |
| --- | --- |
| options | { version: string; versionName?: string; } |

---

### **delete(...)**

`delete(options: { version: string; }) => Promise<void>`

delete version in storage

| Param | Type |
| --- | --- |
| options | { version: string; } |

---

### **list()**

`list() => Promise<{ versions: string[]; }>`

get all available versions

**Returns:** `Promise<{ versions: string[]; }>`

---

### **reset()**

`reset() => Promise<void>`

set the original version (the one sent to Apple Store / Google Play Store) as current version

---

### **current()**

`current() => Promise<{ current: string; }>`

get the current version, if none are set it return 'default'

**Returns:** `Promise<{ current: string; }>`

Live update capability are coming soon

### **reload()**

`reload() => Promise<void>`

reload the view

---

### **versionName()**

`versionName() => Promise<{ versionName: string; }>`

Get the version name, if it was set during the set phase

**Returns:** `Promise<{ versionName: string; }>`

### **notifyAppReady()**

`notifyAppReady() => Promise<void>`

notify native plugin that the update is working, only in auto-update

### delayUpdate**()**

delayUpdate`() => Promise<void>`

skip update in the next app backgrounding, only in auto-update

### cancelDelay**()**

cancelDelay`() => Promise<void>`

let update in the next app backgrounding happen, only in auto-update

## Package

Whatever you choose to name the file you download from your release/update server URL, the zip file should contain the full contents of your production Capacitor build output folder, usually ``{project directory}/dist/`` or ``{project directory}/www/``. 

This is where `index.html` will be located, and it should also contain all bundled JavaScript, CSS, and web resources necessary for your app to run.

Do not password encrypt this file, or it will fail to unpack.

## Download events

**Listen to download events**

<aside>
💡 On iOS, Apple doesn't allow you to show a message when the app is updated, so you can't show a progress bar.

</aside>

```jsx
import { CapacitorUpdater } from 'capacitor-updater';

CapacitorUpdater.addListener('download', (info: any) => {
  console.log('download was fired', info.percent);
});
```

### Angular specific

You need to use ngZone to let the event be detected in angular

```jsx
public updatingDownloadProgress: number = 0;
constructor(
  ...
  private ngZone: NgZone
  ...) {
	CapacitorUpdater.addListener("download", (state: DownloadEvent) => {
	      this.ngZone.run(() => {
	        this.updatingDownloadProgress = state.percent; 
	      });
	    });
}
```

### Dev flow

When you develop, be sure to remove the app from the device. Otherwise, you will not see your change.
Otherwise, you will stay stuck on the downloaded code.

> I’m looking for a better solution, detect we are in dev is difficult and know when reset or not
> 

## Auto-updates

This is a different section in the doc, click here to access:

[](https://doc.capgo.app/Auto-update-2cf9edda70484d7fa57111ab9c435d08)

## Statistics

Starting from version 1.3.0 the update system send stats!

By default, all stats are sent to our server, to understand usage.

<aside>
💡 No private data are sent for stats, only random UUID, version update, version native app, platform, action, and app ID.

</aside>

If you want to send data to your server instead, change the config below:

```tsx
// capacitor.config.json
{
	"appId": "**.***.**",
	"appName": "Name",
	"plugins": {
		"CapacitorUpdater": {
			"statsUrl": "YOUR_URL"
		}
	}
}
```

What your server will receive is :

```tsx
{
	"app_id": "**.***.**", // app identifier in the store
	"device_id": "*******", // unique id per app install
	"platform": "ios", // or android
	"action": "set", // can be set, delete, set_fail, reset, revert
  "version_name": "1.2.3", // version of the web build
  "version_build": "1.2.0", // version of the native build
}
```

You can also totally disable it, with empty string.
Keep in mind, statistic are made private friendly and help me to understand how people use the plugin, to resolve issue and improve it.

### Demo app for manual update

[demo_cap_updater.mov](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e5beb0b2-d849-4218-b230-2f46970968c7/demo_cap_updater.mov)

[GitHub - Cap-go/demo-app: demo app with manual and auto mode](https://github.com/Cap-go/demo-app)