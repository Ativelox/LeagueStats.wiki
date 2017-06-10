# Getting started

Launch **LeagueStats.java** or the **jar-file** of our _release candidates_. The **jar-file** is located in the **.zip** archive usually named _leagueStats-vX.X.jar_, where _X.X_ is the version history. Make sure to:
- Get your own [Riot API-Key](https://developer.riotgames.com/)
- Select the region of the summoner you want to look up
- Enter an appropriate summoner name for the given region

An application run for the summoner **Teeseuss** could look as follows:

![User Interface](http://i.imgur.com/WAU63v8.jpg)

# Important 
Take note, that this application will need up to several minutes to launch its interface, since we don't have a production key, and have to rely on the development key which is restricted to 10 GET-requests per 10 seconds. So this application utilizes sleeps to not exceed the rate-limits.

This application will fetch quite a few amount of images from Riot's Data Servers at the first launch, causing the application to need even longer to launch on the first startup. After the first startup it will get those images from its own cache.

Also take note that this application will create a **config.ini** and a **cache** directory next to the **jar-file**. Deleting the cache results in a re-fetching of the images.


# Miscellaneous
If you want to change the Region or the Summonername, you can simply change the values in the **config.ini** next to your **jar-file**. Alternatively you can also just delete the **config.ini** this resets the configurations and you'll have to re-enter the three values.

If you want to see logs you can start this application from the **cmd** if you're on windows or the **shell** on linux.