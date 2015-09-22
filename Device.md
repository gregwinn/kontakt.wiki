# Device
This includes regular beacons along with cloud beacons

----

#### Device.list({options})
http://docs.kontakt.io/rest-api/stable/resources/#device-device-overview
Lists all devices attached to your account. You may add additional options as a hash to limit the list.

##### options
All options should be passed as a hash based on the 'name' attribute from Kontakt device overview.

__Example__
```
Kontakt::Device.list
```
Using without options will return ALL devices.

__Example with options__
```
Kontakt::Device.list({deviceType: "CLOUD_BEACON", managerId: "xxxxxx-xxxxx-xxxxxxxx"})
```
This will return all `CLOUD_BEACON` assigned to `managerId`.

----
#### Device.unassigned("managerId")
http://docs.kontakt.io/rest-api/stable/resources/#device-get-devices-not-assigned-to-a-venue
Lists all devices not assigned a venue

__Example__
```
Kontakt::Device.unassigned("xxxxxx-xxxxx-xxxxxxxx")
```

----
#### Device.assign_venue("venueId", "deviceId")
http://docs.kontakt.io/rest-api/stable/resources/#device-assign-devices-to-a-venue
Assign a device to a venue.

__NOTE:__ `deviceId` is the UUID and NOT the short ID provided by Kontakt

__Example__
```
Kontakt::Device.assign_venue("xxxxxx-xxxxx-xxxxxxxx", "xxxxxx-xxxxx-xxxxxxxx")
```

----
#### Device.assign_manager("managerId", "deviceId")
http://docs.kontakt.io/rest-api/stable/resources/#device-assign-devices-to-a-manager
Assign device(s) to a manager.

__NOTE:__ `deviceId` is the UUID and NOT the short ID provided by Kontakt

__NOTE 2:__ `deviceId` can contain more then one ID, it should be a comma separated `string`

__Example__
```
Kontakt::Device.assign_manager("xxxxxx-xxxxx-xxxxxxxx", "xxxxxx-xxxxx-xxxxxxxx,xxxxxx-xxxxx-xxxxxxxx")
```

----
#### Device.by_id("uniqueId")
http://docs.kontakt.io/rest-api/stable/resources/#device-get-device-by-unique-id
Find a device by uniqueId (the short ID on the beacon sticker 'Y0lo')

__Example__
```
Kontakt::Device.by_id("Y0lo")
```

----
#### Device.status("uniqueId")
http://docs.kontakt.io/rest-api/early-access/resources/#device-get-device-status
Status is only updated once a Cloud beacon has seen the device, and has reported it back to Kontakt.

__Example__
```
Kontakt::Device.status("Y0lo")
```

----
#### Device.update("uniqueId", "deviceType", {options})
http://docs.kontakt.io/rest-api/stable/resources/#beacon-update-a-beacon
Update the beacons attributes.

__NOTE:__ `uniqueId` is the short ID used on the sticker NOT the UUID.

__Example__
```
Kontakt::Device.update("Y0lo", "BEACON", {alias: "MyBeacon", minor: 836})
```