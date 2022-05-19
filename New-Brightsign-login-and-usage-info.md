* You can still log in one at at time via web like we have always done, but- you can download [BrightAuthor:connected](https://www.brightsign.biz/downloads/xt4-series)  it can be used on Mac or PC. It is also available as a Chrome browser application at https://bsn.cloud/.
* Here is Docs for BrightAuthor:Connected
* To log in, the user name is [libtech.support@oregonstate.edu](mailto:libtech.support@oregonstate.edu), PW same as the admin password on the players
* On the main dashboard page there is a thermometer icon in the upper right, that gives you pretty graphs of Ok, Error, and warnings
* Under Network, you can see all of the players, if you click on the gear icon for a player, it takes you to the same interface as the web management we’ve been using
* Some of them say they are set up different than others, I was playing around with different settings. it doesn’t seem to matter much
* Under admin -> device setup library I made config files for each one. this will auto provision any we do a factory reset on / want to change settings on. we can edit those if we ever want to change things To make that change on the player, you can re-provision by clicking on the gear icon for that player, and under control there is now a “Reprovision Device” option
* The first one I didn’t pre-create a setup file for, so it worked differently (thus a few being different) and that one created a restore URL, so I went ahead and copied that URL to the other ones. It doesn’t get created when you set it up as using local storage.
* reprovisioning does not copy in our custom autorun.brs file, so after you’ve done the initial setup you still need to copy in the proper autorun.brs file through the SD tab like before.
* I did notice the default autorun.brs file has all kinds of things in it compared to ours, so we should probably compare and figure out if we should be using any of those settings. I’ll poke at that at some point.
