# Display a Google map
* Current location
* Parking markers contain Remaining slots in a location (ex: within radius of 3km)
* Click on a parking marker -> Show parking details
## Todos
* Learn Google Map API **(Hanh, 2 days)**
   * Get current location
   * Zoom in a location (in a country, in a city, in a district)
   * Customize a marker 
      * Show remaining slots in marker
   * Load the map within radius of 3km
   * Get event click on a marker

**Need Info**
* Get and parse data get from web services **(Huy, 0.5 days)**
* Unit test for services **(Huy, 0.5 day)**
* Update data in "realtime" (ex: polling every 20s) **(Huy, 1.5 day)**
# Parking detail 
* Parking address
* Remaining/total slots
* Distance from current location to parking

![Parking detail](https://github.com/thaoln87/SParking/blob/master/Parking%20detail.png)
> NOTE:
> When user clicks on a marker, application navigate to parking detail screen, the map in this screen shows marker on this parking location only and disable dragging/zoom in/zom out on the map

## Todos **(Hanh)**
* Get the address form location (latitude, longitude) **(0.5 day)**
* Calculate distance between two locations **(1 day)**
# Login user's information **(Huy)**
* Save in local database: Phone number
* Help to restore previous map state
## Todos
* Get Owner phone number **(1 day)**

**Need Info**
* Read/Write data to device database
# Design
* Research Android material **(Thao, 0.5 day)**
* Parking detail UI **(Hanh, 1 day)**
* Navigation menu **(Thao, 1 day)**
