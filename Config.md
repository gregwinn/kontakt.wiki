# Config
When a config is created, it is not automatically synchronized with the target device until it is pushed from a smartphone (running our mobile app) or Cloud Beacon within range of the device. The config will show as pending in both the API and in your Web Panel view. Once the device comes into range and has been synchronized, the pending configuration will be deleted.

Cloud Beacons will update automatically when the device connects to the kontakt.io cloud (wifiScanInterval).

Beacons in range of a Cloud Beacon will be updated when the Cloud Beacon connects to the cloud. They can also be updated when a smartphone running the kontakt.io mobile app comes into range of the Beacon.

If a pending config exists for a device, a further create operation will overwrite the pending config.

----

#### Config.pending("deviceType")
http://docs.kontakt.io/rest-api/early-access/resources/#config-get-pending-configs
List all pending configurations for Devices

__Example__
```
Kontakt::Config.pending("cloud_beacon")
```

----

#### Config.pending_by_id("uniqueId")
http://docs.kontakt.io/rest-api/early-access/resources/#config-get-pending-configs-by-uniqueid
List all pending configurations for Device

__Example__
```
Kontakt::Config.pending_by_id("y0L0")
```

----

#### Config.create("uniqueId", "deviceType", options = {})
http://docs.kontakt.io/rest-api/early-access/resources/#config-create-config
Create a new configuration for devices. After sending this request (if not a cloud_beacon) the device will not be updated until the beacon is seen by a cloud.

__Example__
```
Kontakt::Config.create("y0lO", "beacon", {minor: 3511, major: 700, txPower: 2})
```