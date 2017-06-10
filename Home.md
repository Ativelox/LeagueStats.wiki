# Getting started

Launch **LeagueStats.java** or the **jar-file** of our _release candidates_. Make sure to:
- Get your own [Riot API-Key](https://developer.riotgames.com/)
- Select the region of the summoner you want to look up
- Enter an appropriate summoner name for the given region

An application run for the summoner **Teeseuss** could look as follows:

![User Interface](http://i.imgur.com/WAU63v8.jpg)

# Miscellaneous
If you want to change the Region or the Summonername, you can simply change the values in the **config.ini** next to your **jar-file**. Alternatively you can also just delete the **config.ini** this resets the configurations and you'll have to re-enter the three values.

Also take note, that this application will need up to several minutes to launch its interface, since we don't have a production key, and have to rely on the development which is restricted to 10 GET-requests per 10 seconds. So this application utilizes sleeps to not exceed the rate-limits.
