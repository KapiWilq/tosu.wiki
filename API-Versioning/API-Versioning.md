Starting with tosu X.Y.Z, you can use different versions of v2 and Precise APIs to get more accurate data

## How to use

You can use new versions of APIs in two ways:
1. Using tosu's `socket.js`
2. Using `WebSocket`/`ReconnectingWebSocket` directly

> [!NOTE]
> The API version must be a positive integer. If the value is omitted or invalid (e.g. `-5`, `null`, `"undefined"`, `"abc123"`), the **version 1** of an API will be used. If the version is a fractional number, the decimal component gets truncated (e.g. `3.14159 -> 3` - version 3 will be used)

### Using tosu's `socket.js`

Ensure your `socket.js` is at least version **0.2.0** - if it's an older version, [download the new version](https://github.com/tosuapp/counters/blob/master/quickstart/js/socket.js)

When connecting with either of the APIs, the function signature now looks like this:
```js
socket.api_v2(callback, filters, apiVersion)
socket.api_v2_precise(callback, filters, apiVersion)
```

Callback and [filters](https://github.com/tosuapp/tosu/wiki/Apply-filters-to-websocket) remain the same, `apiVersion` is an optional parameter

### Using `WebSocket`/`ReconnectingWebSocket` directly

Simply add the `v` parameter to the WebSocket URL:
```js
const socket = new ReconnectingWebSocket(`ws://${window.location.host}/websocket/v2?v=6`);
```

## JSON Response Previews

You can get a preview of how the data is structured in different version by simply adding the `v` URL parameter to the URL:
- `/json/v2?v=2`
- `/json/v2/precise?v=2`

> [!NOTE]
> The API version must be a positive integer. If the value is omitted or invalid (e.g. `-5`, `null`, `"undefined"`, `"abc123"`), the **latest version** of an API will be used. If the version is a fractional number, the decimal component gets truncated (e.g. `3.14159 -> 3` - version 3 will be used)

## Version History

### Version 1

Initial version


### Version 2

#### Precise API

`keys` is now an array of keys in both tourney and regular data:
```ts
interface KeyOverlayButton {
    name: string;
    isPressed: boolean;
    count: number;
}
```

Examples:
- osu!catch in osu!(stable)
```json
{
    "currentTime": 0,
    "keys": [
        {
            "name": "L",
            "isPressed": false,
            "count": 0
        },
        {
            "name": "R",
            "isPressed": false,
            "count": 0
        },
        {
            "name": "D",
            "isPressed": false,
            "count": 0
        }
    ],
    "hitErrors": [],
    "tourney": []
}
```
- osu!standard in osu!(lazer)
```json
{
    "currentTime": 0,
    "keys": [
        {
            "name": "B1",
            "isPressed": false,
            "count": 0
        },
        {
            "name": "B2",
            "isPressed": false,
            "count": 0
        },
        {
            "name": "B3",
            "isPressed": false,
            "count": 0
        }
    ],
    "hitErrors": [],
    "tourney": []
}
```