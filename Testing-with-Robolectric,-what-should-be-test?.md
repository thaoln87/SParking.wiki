# What to test - UI Test
* Business logic
   * Navigation
   * Functionality (integrate with Mockito)
* Basic view validation
## Common examples
* Ensure the activity and view elements are not null.
### Business logic
#### Navigation
##### Ensure that your intent starts the correct thing.
* Target
   * Ex: If user logged in, the main screen is navigated, otherwise, the login screen
* Passed data
   * Ex: If user clicks parking marker, parking field data is passed to parking details fragment.
##### Ensure that the proper resources are used for view elements.
   * Ex: If parking details fragment is launched with null parking field data, the text views show default data that get from **resources** (string, drawable,..).
#### Functionality
* We want to ensure that a certain action was performed but not an actually run.
* By creating abstract or base object or interfaces, we can **mock** and **test behaviors**.

For example, when user clicks login button that make an API call, we should check **Login function** that invokes the API **has been called**, but **avoid** making the actual call.
### Basic view validation
#### Ensure that fragments are present.
   * Ex: When main screen is launched, menu/navigation/tab fragment, content fragment are present
#### Ensure toasts are shown.
   * Ex: If location permission request is denied, a toast that says "permission denied" is shown
#### Ensure expected view elements are visible on the screen.
   * Ex: When user navigates to parking details screen, there are some visible text views: parking name, empty slots, total slots.
#### Ensure items are hidden when expected.
   * Ex: If current location was not determined, the text view that shows distance between current location and parking is hidden.

# What NOT to test
* Views element style
# References
* http://chariotsolutions.com/blog/post/android-unit-testing-with-robolectric/


