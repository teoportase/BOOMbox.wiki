---
### Welcome to BOOMbox!

*Note: This project was imported from Gitlab, but the wiki did not transfer completely unfortunately. Wiki information and image transfer in process.*

![boombox-page2](uploads/d59279c90e4a6af4c440648b7c633627/boombox-page2.png)


## About 

**BOOMbox** is a system inspired by the classic boombox, a music-playing device using cassettes or CDs popularized in the 1970s and 1980s. We built it using the Seeed Wio Terminal, a Grove Speaker, and the Grove LED bar. Since we are in the 21st century, technology has advanced, so we have a connected web app to our music player. It allows you to play songs, like them, and contains an "About us" page with some fun quotes from each member :) The speaker has an 8-bit quality to it, so it still has some of that nostalgia (just barely).


## Features & Requirements
- v0.1 ([repo](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/milestones/1#tab-issues),  [wiki](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/wikis/Milestone%20v0.1))
- v0.5 ([repo](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/milestones/2#tab-issues),[wiki](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/wikis/Milestone%20v0.5))
- v1.0 ([repo](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/milestones/3#tab-issues), [wiki](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/wikis/Milestone%20v1.0))

Go to [milestones](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/milestones?sort=due_date_desc&state=all).

## Documentation
- [System Design](System-Design)
- [User Manual](https://git.chalmers.se/courses/dit113/2023/group-12/boombox/-/wikis/User-Manual)

## Resources

We used multiple sources throughout the project, including:
- [inspiration](https://seantrane.com/posts/logical-colorful-github-labels-18230/) for the issue labels used
- [Trello board](https://trello.com/invite/b/Qz8g6M05/ATTIa8d0eff3a0f1eed7606a9118365815bc97F78DC5/boombox) used as a Kanban board
- [Spotify](https://open.spotify.com/?) for the GUI layout inspiration

## Tech Stack

We used multiple technologies throughout the project, including:

**Hardware**
- [Seeeduino Wio Terminal](https://wiki.seeedstudio.com/Wio-Terminal-Getting-Started/)
- [Grove Speaker](https://wiki.seeedstudio.com/Grove-Speaker/)
- [Grove LED bar](https://wiki.seeedstudio.com/Grove-LED_Bar/)
- [Extra battery](https://www.seeedstudio.com/Wio-Terminal-Chassis-Battery-650mAh-p-4756.html?queryID=efb6faccaebf56fd6b9b2c02df2d36f6&objectID=4756&indexName=bazaar_retailer_products)
- [2 wires](https://www.seeedstudio.com/Grove-Universal-4-Pin-20cm-Unbuckled-Cable-5-PCs-Pack-p-749.html?queryID=9c7878f0bee30d7e0794cd8819b9e075&objectID=1822&indexName=bazaar_retailer_products)

**Software**
- [Blazor Webassembly](https://learn.microsoft.com/en-us/aspnet/core/blazor/?view=aspnetcore-7.0)
- [Eclipse Mosquitto](https://mosquitto.org/man/mosquitto-8.html)
- [Arduino IDE](https://www.arduino.cc/en/Guide)

**Web app libraries**
- [MQTTnet](https://github.com/dotnet/MQTTnet)
- [Blazored.LocalStorage](https://github.com/Blazored/LocalStorage)
- [bUnit](https://bunit.dev/)

**Arduino libraries**
- [PubSubClient library](https://pubsubclient.knolleary.net/api) by Nick O'Leary
- [Seeed Arduino rpcWiFi library](https://github.com/Seeed-Studio/Seeed_Arduino_rpcWiFi) by Hongtai Liu
- [Seeed Arduino rpcUnified library](https://github.com/Seeed-Studio/Seeed_Arduino_rpcUnified) by Hongtai Liu
- [Seeed Arduino FS library](https://github.com/Seeed-Studio/Seeed_Arduino_FS) by Hongtai Liu
- [Seeed_Arduino_mbedtls library](https://github.com/Seeed-Studio/Seeed_Arduino_mbedtls) by Peter Yang
- [Seeed Arduino SFUD library](https://github.com/Seeed-Studio/Seeed_Arduino_SFUD) by Seeed Studio

**Python libraries**
- [music21](http://web.mit.edu/music21/)

## Contributors
- [Adrian Hassa](https://git.chalmers.se/hassa)
- [Arvin Rahimi](https://git.chalmers.se/arvinra)
- [David Boram Hong](https://git.chalmers.se/davidbor)
- [Ionel Pop](https://git.chalmers.se/ionelal)
- [Marko Mojsov](https://git.chalmers.se/mojsov)
- [Teodora Portase](https://git.chalmers.se/portase)