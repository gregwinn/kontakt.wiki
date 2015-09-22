# Firmware
Gives you access to Firmware information per device.

----
#### Firmware.latest(["uniqueId"], options = {deviceType: ""})
http://docs.kontakt.io/rest-api/stable/resources/#firmware-get-latest-firmware-information
Get latest Firmware information: If no firmware update is available for the specified devices, then an empty JSON object will be returned.

__NOTE:__ `uniqueId` is the short ID used on the sticker NOT the UUID.

__Example__
```
Kontakt::Firmware.latest("Y0lo,Y2kf")
```