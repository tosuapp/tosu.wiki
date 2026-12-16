> [!WARNING]
> This page was last edited more than a year ago (`Sep 28, 2024`) and may contain outdated information.

Welcome to the tosu wiki!

[settings API](#settings-api) &#8203; &#8203; [socket wrapper](#socket-wrapper) &#8203; &#8203; [api](#web-and-websocket-api) &#8203; &#8203; [files api](#files-api) &#8203; &#8203; [fixing issue](#fixing-issues) &#8203; &#8203; [ingame overlay](#in-game-overlay)

<br>

# Features

## Settings API

Since `tosu` version **2.6.0** we have brand new feature that allow to <ins>**_customize_**</ins> overlays using **`Settings Api`**. <br>
Example: [KeyOverlay by cyperdark](https://x.com/cpol_owo/status/1788186987372953682)

See A [small tutorial](https://github.com/KotRikD/tosu/wiki/How-to-add-settings-to-a-pp-counter) on how to add **`Settings Api`** to your overlay.

<br>

## Socket wrapper

Thing to <ins>**_simplify_**</ins> interaction with websocket and settings api (with autocomplete)
use this [script.js](https://raw.githubusercontent.com/cyperdark/osu-counters/master/quickstart/js/socket.js) in your pp counter

> Example of usage [can be found here](https://github.com/cyperdark/osu-counters/blob/master/quickstart/index.js)

<br>

## Web and Websocket api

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

## Files api

* current skin - `/files/skin/{filename}`
* all beatmaps - `/files/beatmap/{path}` (or `/Songs/{path}`)

<br>

## In-game overlay

Enable `ENABLE_GOSU_OVERLAY` in tosu [dashboard](http://127.0.0.1:24050/?tab=2) or in `tosu.env`: `ENABLE_GOSU_OVERLAY=true`. <br>
Quick video tutorial on how to setup it: [link](https://github.com/KotRikD/tosu/wiki/How-to-enable-ingame-overlay)

<br>

# Fixing issues

How to see what issue you have (if tosu instantly closes): [read here](https://github.com/KotRikD/tosu/wiki/How-to-know-what-issue-you-have)

1. [The specified module could not be found](https://github.com/KotRikD/tosu/wiki/The-specified-module-could-not-be-found)
2. For others join [discord](https://discord.gg/WX7BTs8kwh) and read **#faq** channel, before asking for help