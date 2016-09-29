Created project and set up first activity as a map view; Map view will be the "home page" of our app.


Updated architecture:
[[images/archi2.png]]

We had some trouble hooking up Android Studio to the emulator and getting our Google Maps Application API key to work but overall we were impressed at how easy it was to generate the first application view. 

Future Goals: We are looking forward to being able to connect to the JSON backend already running at <https://biggamehunter.herokuapp.com> and having events that are present on the web interface also displayed on the mobile one. This will primarily be accomplished by using the google maps API to make custom markers based on the JSON received from the webapp.

Anticipated Challenges: We expect the data reception and presentation end of BGH mobile to be pretty straight forward. However, posting data will likely pose a much greater challenge as we have to ensure that data being posted to the database is correctly formatted and we have to navigate the preexisting authentication system in the rails app. At the moment, we hope to use token authentication.
