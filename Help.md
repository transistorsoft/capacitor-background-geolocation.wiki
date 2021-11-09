# Frequently Asked Questions (FAQ)
- #### [iOS](#iOS-FAQ)
- #### [Android](#Android-FAQ)
- #### [Common](#Common-FAQ)

## iOS FAQ
- TODO

## Android FAQ
#### 1. Build error:  `Could not find :tslocationmanager:`, `Could not find :tsbackgroundfetch:`
```bash
Could not find :tslocationmanager:.
Searched in the following locations:
file:/Users/username/Library/Android/sdk/extras/google/m2repository//tslocationmanager//tslocationmanager-.pom
file:/Users/username/Library/Android/sdk/extras/google/m2repository//tslocationmanager//tslocationmanager-.aar
file:/Users/username/Code/blindApp/blind/android/sdk-manager//tslocationmanager//tslocationmanager-.aar
file:/Users/username/Library/Android/sdk/extras/android/m2repository//tslocationmanager//tslocationmanager-.pom
file:/Users/username/Library/Android/sdk/extras/android/m2repository//tslocationmanager//tslocationmanager-.aar
file:/Users/username/Code/blindApp/blind/android/sdk-manager//tslocationmanager//tslocationmanager-.aar
Required by:
blind:app:unspecified > blind:react-native-background-geolocation:unspecified
```

- You did not follow the [Setup Guides](../#large_blue_diamond-setup-guides)
-------------------------------------------------------------------------------------------------

#### 2. *"When I boot my app in the Android Emulator, no location is recorded even though I'm simulating location"*.

- The plugin does not listen to the device's Location API until the *Motion API* (*accelerometer + gyroscope + magnetometer*) says the device is moving.  The *Motion API* __does not operate in the Android Emulator__.  The plugin does have a backup mechanism for detecting when the device is moving &mdash; a geofence monitored around the last known position.  This *"stationary geofence"* can *sometimes* fire in the Android emulator but not *always*.  You can *force* the plugin to enter the *moving* state using the method `Backgroundgeolocation.changePace(true)`
- See the Wiki [Philosophy of Operation](./Philosophy-of-Operation).
- The best way to test the plugin is by using a *real* device with *real* movement.  Try going outside for 1km walk with the plugin configured with `debug: true` (so you can *hear* the [debug SoundFX](https://transistorsoft.github.io/react-native-background-geolocation/interfaces/config.html#event-debug-sound-effects)). 

-------------------------------------------------------------------------------------------------

#### 3. *"How do I hide the persistent notification "Location Service Activated"*?

- You can't.  This SDK's ability to track location while in the background or terminated is possible only with [*Android Foreground Services*](https://developer.android.com/guide/components/foreground-services).  The Android OS **requires** that *Foreground Services* provide a persistent notification to the user.
- The persistent notification *is* highly configurable.  See the API docs [__`Config.notification`__](https://transistorsoft.github.io/react-native-background-geolocation/interfaces/config.html#notification)

-------------------------------------------------------------------------------------------------

#### 4.  *"Our app is getting rejected by google due to `ACCESS_BACKGROUND_LOCATION`"*.

- See the *Transistor Software* blog [New Google Play Console Guidelines for “Sensitive app permissions”](https://transistorsoft.medium.com/new-google-play-console-guidelines-for-sensitive-app-permissions-d9d2f4911353)

-------------------------------------------------------------------------------------------------

## Common FAQ
- TODO