Welcome to the tosu wiki!

# Features

## files api

* current skin - `/files/skin/{filename}`
* all beatmaps - `/files/beatmap/{path}` (or `/Songs/{path}`)

<br>

## web/socket api

* `/ws` - gosu compatible api
  * `/json` - for preview or [see example here](https://github.com/KotRikD/tosu/wiki/v1-websocket-api-response)
* `/websocket/v2` - tosu own api with a huge amount of new data
  * `/json/v2` - for preview or [see example here](https://github.com/KotRikD/tosu/wiki/v2-websocket-api-response)
* `/websocket/v2/precise` - api for sensetive data, like keyOverlay and error bar
  * `/json/v2/precise` - for preview or [see example here](https://github.com/KotRikD/tosu/wiki/v2-precise-websocket-api-response)
* `/api/calculate/pp` - allow to calculate pp/stats for a beatmap with parameters
  * [Response example](https://github.com/KotRikD/tosu/wiki/api-calculate-pp-response-example)
  * BY DEFAULT IT USES CURRENT BEATMAP (:))
  * All parameters are optional
  * `path` - Path to .osu file. Example: C:/osu/Songs/beatmap/file.osu
  * `mode` - Osu = 0, Taiko = 1, Catch = 2, Mania = 3
  * `mods` - Mods id. Example: 64 - DT
  * `acc` - Accuracy % from 0 to 100
  * `nGeki` - Amount of Geki (300g / MAX)
  * `nKatu` - Amount of Katu (100k / 200)
  * `n300` - Amount of 300
  * `n100` - Amount of 100
  * `n50` - Amount of 50
  * `nMisses` - Amount of Misses
  * `combo` - combo
  * `passedObjects` - Sum of nGeki, nKatu, n300, n100, n50, nMisses
  * `clockRate` - Map rate number. Example: 1.5 = DT

<br>

# Settings API

A small tutorial [link](https://github.com/KotRikD/tosu/wiki/How-to-add-settings-to-a-pp-counter)

<br>
<br>

# Socket wrapper

thing to simplify interaction with websocket and settings api (with autocomplition)
use this [script.js](https://raw.githubusercontent.com/cyperdark/osu-counters/master/quickstart/js/socket.js) in your pp counter

> Example of usage [can be found here](https://github.com/cyperdark/osu-counters/blob/master/quickstart/index.js)

<br>
<br>

# Fixing issues

How to see what issue you have (if tosu instantly closes): [read here](https://github.com/KotRikD/tosu/wiki/How-to-know-what-issue-you-have)

1. [The specified module could not be found](https://github.com/KotRikD/tosu/wiki/The-specified-module-could-not-be-found)
2. For others join [discord](https://discord.gg/WX7BTs8kwh) and read **#faq** channel, before asking for help

<br>
<br>

# Examples of API's

v1 (gosu) [example.json](https://github.com/KotRikD/tosu/wiki/v1-websocket-api-response)

v2 [example.json](https://github.com/KotRikD/tosu/wiki/v2-websocket-api-response)

v2 precise [example.json](https://github.com/KotRikD/tosu/wiki/v2-precise-websocket-api-response)