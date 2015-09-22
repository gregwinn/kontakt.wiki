# Venue
Venues allow you to group Devices together, normally representing a physical location.

A venue 'belongs' to the manager that created it. Venues can be shared publicly - see Shared venues and devices for more details.

----

#### Venue.list
http://docs.kontakt.io/rest-api/stable/resources/#venue-get-venues
Displays all Venues.

__Example__
```
Kontakt::Venue.list
```
----
#### Venue.create("name", "description", {options})
http://docs.kontakt.io/rest-api/stable/resources/#venue-create-new-venue
Allows you to create a new Venue.

__Example__
```
Kontakt::Venue.create("Venue Name", "A small place", {lat: 52, lng: -118})
```