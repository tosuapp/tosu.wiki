
## First of all you need to have tosu above `2.6.0` version

<br>

# Developers guide

1. Download [this file](https://raw.githubusercontent.com/cyperdark/osu-counters/master/quickstart/js/socket.js) and put to your counter folder
2. Next step add `type="module"` to your script tag. Example: [link](https://github.com/cyperdark/osu-counters/blob/master/quickstart/index.html#L48)
3. Now we can import script and have autocomplete, add this line to your script file. Example: [link](https://github.com/cyperdark/osu-counters/blob/master/quickstart/index.js#L2)
```js
import WebSocketManager from 'PATH_TO_DOWNLOADED_SCRIPT';

// example
import WebSocketManager from './js/socket.js';
```
<br>

4. After that we can initialize out websocket thing, to receive ingame data, or counter settings

```js
const socket = new WebSocketManager('127.0.0.1:24050');
```
<br>

5. Okay, now we can add code to listen for commands response, such as `getSettings`
```js
// Listen to command updates
socket.commands((data) => {
  try {
    const { command, message } = data;
    // get updates for "getSettings" command
    if (command == 'getSettings') {
      console.log(command, message); // print out settings for debug
    };

    
  } catch (error) {
    console.log(error);
  };
});
```
<br>

6. So, once settings will be updated in dashboard, we will receive realtime updates. But we also want to get settings on startup, to do so, we need to add this line of code somewhere (you need to call it only once)
> window.COUNTER_PATH WILL WORK ONLY IF YOU OPEN COUNTER VIA URL LIKE THIS: http://127.0.0.1:24050/quickstart/
```js
socket.sendCommand('getSettings', encodeURI(window.COUNTER_PATH));
```

I hope thats all you need to setup it, if you have any questions feel free to ask them in discord: [link](https://discord.gg/WX7BTs8kwh)

<br><br>

# How to add new settings

1. First of all download [tosu](https://github.com/KotRikD/tosu/releases/latest)
2. And open dashboard, you can find url in tosu console:

![1714853982_Wk8286GH6L](https://github.com/KotRikD/tosu/assets/21735205/7f39df13-10ef-41d7-8dea-806452df10d1)

3. Enable DevMode:

![1714927056_pLva1vpsfD](https://github.com/KotRikD/tosu/assets/21735205/8f9564aa-4fa1-4097-8bde-4dab474b73aa)

4. Click this button to start creating/editing settings

![image](https://github.com/KotRikD/tosu/assets/21735205/a4a6fed5-76e7-4f46-be3a-0ca75f67625d)

5. Here you can add variety off settings, and implement them in your pp counter
   1. You should always specify uniqueID, you'll use it to get it inside pp counter

![1714854338_wdFrpKUOZP](https://github.com/KotRikD/tosu/assets/21735205/6ef6ad49-0c63-459c-8e75-355fa2991fd9)

6. After you added options, click "Update settings"