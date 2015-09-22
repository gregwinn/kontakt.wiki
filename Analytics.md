# Analytics
Kontakt.io Cloud Beacons are continuously scanning in-range BLE Beacons and WiFi devices.
The information collected is transmitted to the Kontakt.io Cloud each time the Cloud Beacon connects - dataSendInterval.

You can query client metrics and dwell time metrics for your Cloud Beacons, and range metrics for your Venues.

----

#### Analytics.metrics_ranges("venue_id", "startTime", options = {endTime: Time.now.to_i, maxResults: 100})
http://docs.kontakt.io/rest-api/stable/resources/#analytics-range-metrics
Using a Cloud Beacon, you may view near by BLE devices.

__Example__
```
Kontakt::Analytics.metrics_ranges("xxxxxx-xxxxx-xxxxxxxx", (Time.now - 3600).to_i, {iso8601Timestamps: true, maxResults: 10})
```