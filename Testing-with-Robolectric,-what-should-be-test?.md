# What to test
* Business logic (ex: navigation)
* Basic view validation
* Functionality (integrate with Mockito)
## Common examples
* Ensure the activity and view elements are not null.
### Basic view validation
#### Ensure that fragments are present.
   * Ex: When main screen is launched, menu/navigation/tab fragment, content fragment are present
#### Ensure toasts are shown.
   * Ex: If location permission request is denied, a toast that says "permission denied" is shown
#### Ensure expected view elements are visible on the screen.
   * Ex: When user navigates to parking details screen, there are some visible text views: parking name, empty slots, total slots.
#### Ensure items are hidden when expected.
   * Ex: If current location was not determined, the text view that shows distance between current location and parking is hidden.
### Business logic
#### Ensure that your intent starts the correct thing.
   * Ex: If user logged in, the main screen is navigated, otherwise, the login screen
#### Ensure that the proper resources are used for view elements.
   * Ex: If parking details fragment is launched with null parking field data, the text views show default data that get from resources (string, drawable,..).
# What NOT to test
* Views element style
# Best practices
## Simplify the architecture
By creating abstract or base object or interfaces, we can test shared behavior in one place instead of several.
## Mock/stub functionality
We want to ensure that a certain action was performed but not an actually run.
* For example, when user clicks login button that make an API call, we should check **Login function** that invokes the API **has been called**, but **avoid** making the actual call.
# References
* http://chariotsolutions.com/blog/post/android-unit-testing-with-robolectric/


