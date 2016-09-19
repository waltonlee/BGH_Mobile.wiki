BigGameHunter is a community building app for university campuses where users can find people who enjoy playing the same kinds of games e.g. video games, board games or sports. Users can create events for certain gametypes, notifying other people who enjoy playing that game. There is a parallel web-app hosted at biggamehunter.herokuapp.com

The target audience of BGH are University students who enjoy playing sports or games and wish to find others with similar interests.

[[images/add_game.png | height = 256px]][[images/game_description.png| height = 256px]]
[[images/list_view.png | height = 256px]][[images/map_view.png | height = 256px]]

* Diagram or sketch the architecture of the platform. The platform is what that powers the app. It is very difficult to build an app without any dependencies. An example is Instagram. Read about what powers Instagram: http://instagram-engineering.tumblr.com/post/13649370142/what-powers-instagram-hundreds-of-instances

Database: PostGresQL
Dependencies/APIs: Google Maps, Devise (Account Handling), Redis & Resque (Backgrounding & Emails).

The app will primarily allow users to register accounts, create game instances denoting type of game, location and start/end times. Additionally, users will get a notification when a person they are following makes a game or a game that they like has a new instance made. Users can view games either in a list or on a map. They can then join games.

List and briefly describe the secondary functionality of the app, the functions and transactions of the app that are nice to have only if time allows.

Secondary features include sending emails when a relevant activity occurs. Additionally, games can be described as having not enough people and users can join the game to fill up the game.

The app would make use of GPS.

Potentially the largest challenge/limitation we may run into is our aim to link the mobile application to the currently up-and-running web-app. This involves linking the database and backend services are all communicating with each other properly.

For me, Derek, it's also going to be a challenge to thoroughly understand the pre-existing codebase that powers the web interface for this application.

We hope to start by pitching the app to local campus groups so that they can use its functionality to help plan and organize their upcoming events.