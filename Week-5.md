# Progress

After finishing work on an MVP for the previous week, we decided to make lighten the focus on development a little bit this week.

We started to work on the UI to allow for increased functionality of the application. This mostly consisted of learning about Fragments, FragmentActivity, and the Drawer view. In order to make the map more interactive without clutter the UI with a bunch of buttons that hovered over the map constantly, we use a navigation drawer to hold the future actions. These actions will eventually include things like Login/Logout, creating a new event, filtering events displayed on the map by category and other useful features.

We also began to work on the Rails server responses that will allow the mobile application to authenticate with the APIs so that mobile users will be able to create new content instead of just being able to view it.

# Challenges

Implementing the navigation drawer was harder than expected, this was mostly due to the precision required to open the drawer in the emulator using a mouse. Eventually we decided to just download the application to a phone and attempt to open the drawer there, when we realized that the drawer had been functional the entire time we were just unable to perform the correct motion to open it. 