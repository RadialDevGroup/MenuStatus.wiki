**Do all steps in desktop and mobile views.**

## OAuth
1. Launch the MenuStatus App, go into the Preferences menu option, and insure that the "Sign In Automatically" option is not checked. Exit the App.
1. Launch the OSX "Keychain Access" app, and search for "MenuStatus", if you have an entry for a stored token, right click it and delete the token.
1. Relaunch the MenuStatus App. Choose the "Sign In" menu option. A new tab should appear in your web browser.
1. You should see a request for Read / Write access to your slack profile. Click the Authorize button and then the "Open MenuStatus" button in the browser's dialog prompt.
1. The app should now be logged in and display your current slack status.

## Sign in / Sign out
1. Launch the MenuStatus App.
1. The different configured status menu options should all be disabled (greyed out), there should be a "Sign In", "Preferences", and "Quit" menu option that are enabled (not greyed out).
1. Select the "Sign In" menu option.
1. The menubar icon should immediately update to your current slack status emoji.
1. The configured status menu options should now be enabled (not greyed out). There should now be a "Sign Out" menu option in place of the "Sign In" option.
1. Select the "Sign Out" menu option.
1. The configured status menu options should now be disabled again, and the "Sign Out" menu option should again read "Sign In".

## Changing a status
1. Launch the MenuStatus App.
1. Select the "Sign In" menu option.
1. Select a status menu option different from your current status.
1. The menubar icon should update to the new status icon immediately. Your server status should now be updated to the newly selected status text and emoji.

## Preferences Menu Option
1. Launch the MenuStatus App.
1. Select the "Preferences" menu option.
1. The app should now display the preferences window.
1. Close the window.
1. Launch another MacOS application, so it displays a window that is now the foreground window.
1. Select the "Preferences" menu option again from the menubar status icon.
1. The preferences window should be displayed again, and be the foreground window (darker title bar).

## Quit Menu Option
1. Launch the MenuStatus App.
1. Select the "Quit" menu option.
1. The app should now be exited.

## Preferences: Sign In Automatically
1. Launch the MenuStatus App.
1. Select the "Preferences" menu option.
1. Check the "Sign In Automatically" checkbox and close the window and exit the app.
1. Relaunch the MenuStatus App.
1. The app should sign in automatically and the menubar icon should have updated to your current slack status.
1. The configureable status menu options should now be enabled (not greyed out).

## Preferences: Edit an existing configureable status menu option
1. Launch the MenuStatus App.
1. Select the "Preferences" menu option, then the "Statuses" tab.
1. The first option in the table should be selected automatically.
1. The Status Emoji section should display a unicode field, a picture of the unicode icon, and a shortcode field.
1. The Status Text section should display a field with the current status text.
1. Click into the unicode field, and delete the existing code. A question mark should be displayed next to the field label, and in the table.
1. Try to type the letter 'g'. Nothing should be displayed.
1. Type the string '1f3f0'. A castle should be displayed to the left of the field label and in the table.
1. Delete the current string in the shortcode field. Type ':european_castle:'.
1. Delete the current string in the status text field. Type 'Working in a castle'. The text should have updated in the table to left.
1. Close the preferences window.
1. Click the menubar icon, there should now be a status shown with the castle icon and the 'Working in a castle' text. Click it.
1. The status in your slack app should be updated with the correct emoji and status text.
1. Close the MenuStatus App and relaunch it.
1. Click the menubar icon. The castle and 'Working in a castle' option should be present.