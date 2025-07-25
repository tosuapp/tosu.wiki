If you want to reduce amount of sent data you can apply filters to reduce drastically, since tosu have shit ton of data that you probably wont need most of the time. Showcase of how much it differs (for example used DarkAndWhite pp counter):

<img width="800" alt="before filters" src="https://github.com/user-attachments/assets/28b61f61-8cf7-46e3-b1f2-e6fd9d5c8856" />
<img width="800" alt="after filters" src="https://github.com/user-attachments/assets/4f496159-3783-41bd-aec3-d86dff0509c9" />


<br />
<br />


There is two options:
1. Send via [tosu socket.js](#using-tosu-socketjs)
2. Send stringified JSON [via websocket]

<br />

# Using tosu socket.js
1. Download it here: [link](https://github.com/tosuapp/counters/blob/master/quickstart/js/socket.js)
2. Make sure you set script type to `module` in your .html file
```html
<script type="module" src="PATH_TO_YOUR_SCRIPT.js"></script>
```
3. Import socket.js in .js file
```js
import socket_manager from './socket.js';

const websocket = new socket_manager('127.0.0.1:24050');
```
4. Example of applying filters
```js
websocket.api_v2((data) => {
  try {
    // your code here
  } catch (error) {
    console.log(error);
  };
}, [
  /* filter out:
    whole data.profile with other data inside
  */
  'profile',

  /* filter out:
    only data.profile.id and data.profile.name
  */
  {
    field: 'profile',
    keys: ['id', 'name'] // return 
  },

  /* filter out:
    whole data.settings.progressBar
    and only: data.settings.leaderboard.visible, data.settings.leaderboard.type.name
  */
  {
    field: 'settings',
    keys: [
      'replayUIVisible',
      {
        field: 'leaderboard',
        keys: [
          'visible',
          {
            field: 'type',
            keys: ['name']
          }
        ]
      }
    ]
  },
]);
```

<br />

# Using Websocket/Reconnecting websocket
1. Apply filters to your existing counter by sending
```js
websocket.send(`applyFilters:${JSON.stringify(FILTERS)}`)
```
2. Example of applying filters# # ## ### 
```js
const websocket = new ReconnectingWebSocket(`ws://127.0.0.1:24050/ws`);

websocket.onopen = () => {
    console.log("Successfully Connected");
    websocket.send(`applyFilters:${JSON.stringify([
        /* filter out:
          whole data.profile with other data inside
        */
        'profile',

        /* filter out:
          only data.profile.id and data.profile.name
        */
        {
            field: 'profile',
            keys: ['id', 'name'] // return 
        },

        /* filter out:
          whole data.settings.progressBar
          and only: data.settings.leaderboard.visible, data.settings.leaderboard.type.name
        */
        {
            field: 'settings',
            keys: [
                'replayUIVisible',
                {
                    field: 'leaderboard',
                    keys: [
                        'visible',
                        {
                            field: 'type',
                            keys: ['name']
                        }
                    ]
                }
            ]
        },
    ])}`);
};

websocket.onclose = event => {
    console.log("Socket Closed Connection: ", event);
    websocket.send("Client Closed!");
};

websocket.onerror = error => {
    console.log("Socket Error: ", error);
};

websocket.onmessage = event => {
    const data = JSON.parse(event.data);

    // your code here
};
```