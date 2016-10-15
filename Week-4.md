#MVP

Used Retrofit to parse JSON API and place markers on maps in correct locations.

Created a custom View template to render as the infowindow when a map marker is clicked.

Worked on integrating the web UI's custom map markers for the different game types.

##Challenges

Synchronous requests were blocking threads for too long and causing the map to never finish loading. After swapping to the asynchronous API for Retrofit we stopped experiencing these issues.

Icons are currently way too large for the window size and end up covering the entire screen.

The custom view template for the infowindow was difficult to format not knowing how to really use the Android view editor yet.