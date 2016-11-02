This week we focused on static and dynamic testing of our app. We used four different testing tools to gauge the code quality, correctness and security of our app. They are as follows: Android Lint, Twitter Fabric, Brakeman and mock unit testing.

The Android Lint program performs a static analysis of the project code for correctness. The initial issue we had when we ran lint pointed to an improperly referenced library which we dealt with pretty easy.

Twitter Fabric based on Crashalytics is a dynamic testing framework that monitors our app in real time, looking for crashes and their potential causes.

Additionally, we used Brakeman, a static testing gem for monitoring security flaws in rails applications which we built our backend on. The report returned a few errors but for the most part they are legacy errors involved with the version of rails and the gem itself.

Unit testing allowed us to ensure that the Infowindows we were creating for markers contained the information that we wanted them to in the correct locations. As we expand the UI that is dynamically generated, we will increase the number of tests.

##Moving Forward

In these coming few weeks, we plan to increase the amount of functionality in our application before we push the preliminary version to the app store.
