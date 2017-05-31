* Navigation tests:
   * Splashscreen - Login - MainActivity
      * User did not login before -> Go to login screen **(v)**
      * User logged -> Go to main activity directly
   * MainActivity - Parking details
      * Click on a parking marker -> go to parking details
      * Click on other marker (ex: location marker) -> do nothing
   * Parking details - MainActivity
      * Click on back button on appbar -> go to MainActivity
      * Click on back button on device (if exist) -> go to MainActivity

* Parking Details tests:
   * Load `ParkingField` details: `parkingName`, `emptySlots`, `totalSlots` **(v)**
   * Number on marker is empty slots on parking details screen
   * Title on appbar is parking name
   * Select parking time list -> calculate the price
      * Parking time: 1h -> Price: 15000
      * Parking time: 5h -> Price: 75000

* Main activity tests:
   * Drawer navigation
      * First item is Maps **(v)**
      * Click Maps item, MapsFragment is loaded **(v)**
   * There are parking number + 1 (current location) markers 