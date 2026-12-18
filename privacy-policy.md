# Privacy policy — What the Park

**Controller:** the individual developer who publishes What the Park on Google Play. Contact: dzikijezyk5@gmail.com
**Scope:** the Android app, currently Gdańsk only.
**Last updated:** 18 December 2026.

## What the app is for

What the Park detects where the car stopped, says whether that place is a paid parking zone or a private car park, and opens the parking or bank app the user chooses. It does not take payment and it does not create an account.

## What stays on the phone

- licence plates and the names of the car Bluetooth devices the user selected
- the time each Bluetooth device last connected or disconnected, used to order the device list
- parking place and time, position accuracy, and the recognised zone (the last 50 sessions)
- zone corrections the user saved (the last 50 reports)
- the last payment app the user chose
- settings (language, theme, map options)

The data is not sold and is not sent to a publisher server. The only third-party requests are the downloads listed under Internet below. There are no ads and no analytics. Cloud backup is off (`android:allowBackup="false"`), and shared preferences are excluded from backup and device transfer.

## Location

Precise location is used to save the parking spot and compare it with a zone. The app reads the position while it is open, and during a drive while its foreground service shows the "watching for parking" notification. That service starts only after the car is detected (its Bluetooth connects or the phone gets into a vehicle) and stops once the parking spot is known. The app does not ask for background location ("Allow all the time").

Location is provided by Google Play services (fused location provider). Release builds do not write coordinates to logs.

## Other permissions

- Bluetooth (connect): read the names of paired devices so the user can pick the car, and recognise when the car connects or disconnects.
- Physical activity (activity recognition): Google Play services tells the app when the phone gets into or out of a vehicle, so monitoring can start at the start of a drive. The result is used on the phone only and is not stored.
- Notifications: the parking reminder, the "car detected" prompt and the detection notification.
- Internet: the app downloads
  - zone borders from OpenStreetMap (`api.openstreetmap.org`),
  - map tiles from OpenStreetMap (`tile.openstreetmap.org`); a tile request reveals the map area on screen to the tile server,
  - free spaces in municipal car parks from Gdańsk open data (`ckan2.multimediagdansk.pl`).

  None of these requests include the saved parking coordinate.

## Other apps

Payment happens in the parking or bank app the user opens from What the Park, under that app's own privacy policy.

## How long data is kept

The last 50 sessions and reports. Settings → history clears them immediately. Uninstalling the app removes everything.

## Contact

Questions about this policy or your data: dzikijezyk5@gmail.com