Official documentation for the Powder Web API.

### Jump to Topic

- [**Introduction**](https://github.com/jaruba/PowderWeb/wiki/API#introduction)
- [**Authentication**](https://github.com/jaruba/PowderWeb/wiki/API#authentication)
- [**Starting Downloads**](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads)
- [**Ready to Stream**](https://github.com/jaruba/PowderWeb/wiki/API#ready-to-stream)
- [**Download Playlist**](https://github.com/jaruba/PowderWeb/wiki/API#download-playlist)
- [**List Available Streams**](https://github.com/jaruba/PowderWeb/wiki/API#list-available-streams)
- [**Getting Torrent Data**](https://github.com/jaruba/PowderWeb/wiki/API#getting-torrent-data)
- [**Embedding in Websites**](https://github.com/jaruba/PowderWeb/wiki/API#embedding-in-websites)
- [**Getting User Settings**](https://github.com/jaruba/PowderWeb/wiki/API#getting-user-settings)
- [**Transcoding Streams**](https://github.com/jaruba/PowderWeb/wiki/API#transcoding-streams)

***

## Introduction

In order to use the Powder Web API, you need an access key, there are 2 types of access keys:

- user access key
- master key

The most common way of using the API is with a user access key, which is gotten by [authenticating](https://github.com/jaruba/PowderWeb/wiki/API#authentication) to the API with the user's email and password. The reason this is required is because user access keys are generated during the authentication process and have an expiration time.

**For all API calls (except the authorisation call) the user access key or master key need to be added as the `authorization` request header.**

All API calls are GET http requests made to the `/actions` endpoint, and all include a `method` parameter.

The difference between a user access key and a master key is the power you will have with the API. Both access key types support starting downloads, playback and changing settings, but the master key will give access to administrator only settings.

The master key cannot be gotten through authentication, a master key is generated on app start and changes every time you start Powder Web, as it is meant to be used only locally to change advanced settings, not for the use with the API. The master key is printed in the terminal window that you started Powder Web from, and is only visible if you started Powder Web through a terminal.


## Authentication

### Request

To authenticate you need to create a GET request in the form to:
```
/actions?method=login&value=%7B%22email%22%3A%22test%40test.com%22%2C%22password%22%3A%22test%22%7D
```

- The `method` parameter must be `login` for this call.

- The `value` parameter must be a URL encoded JSON string in the form of: `{ "email": "...", "password": "..." }`

### Response

The API will respond with a JSON string in the form of:
```
{
  "token":"fe4a644605bf5e3da9c12a2696645669",
  "expiresOn":1595781786600
}
```
From this response, the `token` is the user access key, which you will need to set as the `authorization` header for all future API calls, and the `expiresOn` value is the unix timestamp (in milliseconds) of the expiration moment of the user access key.


## Starting Downloads

### Request

To start a new torrent download, use:

```
/actions?method=new&torrent=...
```

- The `method` parameter must be `new` for this call.

- The `torrent` parameter must be a URL encoded magnet link

### Response

The API will respond with a JSON string in the form of:
```
{
  "opener":"...",
  "utime":1595177980886,
  "infoHash":"08ada5a7a6183aae1e09d831df6748d566095a10",
  "name":"Sintel [H264 - Eng - Multisubs] [Tntvillage]",
  "totalSize":0,
  "path":false,
  "peers":0,
  "uploadedStart":0,
  "uploadSpeed":0,
  "uploaded":0,
  "downloadSpeed":0,
  "downloaded":0
}
```

It is important to take note of the `utime` and `infoHash` values from this response, as you will use them later on to identify your newly started torrent and in order to stream the content from it.


## Ready to Stream

### Request

To stream newly added torrents, you must first find when they are ready to be streamed, in order to do so, use this API call:
```
/actions?method=isListening&utime=1595177980886
```

Where `utime` is the value received from the [starting downloads](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads) or [list available streams](https://github.com/jaruba/PowderWeb/wiki/API#list-available-streams) API requests.

### Response

The typical response will be a JSON string in the form of:
```
{
  "value":false
}
```

The `value` parameter is a boolean, and can be `false` or `true`, once this parameter returns `true`, the torrent is ready for streaming.


## Download Playlist

To download the playlist of a torrent, use this request:
```
/playlist.m3u?id=c4abdb6d30b1cdae74e1237868dc64d47dfcd714&token=fe4a644605bf5e3da9c12a2696645669
```

Where `id` is the `infoHash` received from the [starting downloads](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads) or [list available stream](https://github.com/jaruba/PowderWeb/wiki/API#list-available-streams) API requests and token is the user access token that is normally set as the `authorization` header.

This request will return a `M3U` playlist containing the streamable videos from the requested torrent.


## List Available Streams

To get the list of available streams, there are 2 different endpoints:

- Torrent list:
```
/actions?method=getall
```

- Youtube-DL Links, Ace Stream streams, SopCast streams, Local Files, etc:
```
/actions?method=getallextra
```

The response from these API requests will be a JSON string containing an array of objects in the form of the [starting downloads](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads) response.


## Getting Torrent Data

### Request

To get additional torrent data (of torrents that have been previously added) use:
```
/actions?method=torrentData&id=08ada5a7a6183aae1e09d831df6748d566095a10
```

Where `id` is the `infoHash` received from the [starting downloads](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads) or [list available stream](https://github.com/jaruba/PowderWeb/wiki/API#list-available-streams) API requests.

### Response

A typical response will be a JSON string in the form of:
```
{
  "name": "Sintel",
  "infoHash": "08ada5a7a6183aae1e09d831df6748d566095a10",
  "files": [
    {
      "length": 129241752,
      "id": "5",
      "name": "Sintel.mp4",
      "streamable": true,
      "progress": 4,
      "downloaded": "493.0 MB",
      "selected": true
    }
  ],
  "swarm":{
    "wires":{
      "length": 7
    },
    "downloadSpeed": 1146852.6,
    "uploadSpeed": 0,
    "downloaded": 4194304,
    "uploaded": 0,
    "paused": false
  },
  "total":{
    "length": 129302391
  },
  "isFinished": false,
  "opener": "magnet:?xt=urn:btih:08ada5a7a6183aae1e09d831df6748d566095a10&dn=Sintel",
  "uploadedStart": 0,
  "path": false
}
```

The `files` array in this response uses an absolute order, which means that for all other purposes where you will need a file index, the order of this array is used to get that file index, which will be the same as the array index for the element.



## Embedding in Websites

To embed in websites, you will first need an embed key, you can get the embed key from the [getting user settings(https://github.com/jaruba/PowderWeb/wiki/API#getting-user-settings) API response.

For further information on embedding in websites, refer to the documentation for the [embedding feature](https://github.com/jaruba/PowderWeb/#embedding-in-websites).


## Getting User Settings

### Request

To get the user settings, you can make a request in the form of:
```
/actions?method=setting&for=getAll
```

### Response

The response will be a JSON string in the form of:
```
{
  "embedToken": "8235bd682c1c5b33b682cb0512a2412a",
  "subLangs": "all",
  "subLimit": 3,
  ...
}
```

## Transcoding Streams

If you require streams that are transcoded for Web Browsers, then it is highly recommended that you use the [embedding feature](https://github.com/jaruba/PowderWeb/wiki/API#embedding-in-websites). Embedding has many advantages as it will also identify the user's browser and transcode the video accordingly for that particular browser.

If, however, you require the transcoding engine to make the videos work in a particular scenario, **and you know what you are doing**, then you can make requests in the form of:
```
/web/08ada5a7a6183aae1e09d831df6748d566095a10/0/360p.mp4?token=fe4a644605bf5e3da9c12a2696645669&maxHeight=404&maxWidth=720&needsAudio=0&needsVideo=0&a=aac&v=h264&forAudio=-1&copyts=-1&forceTranscode=-1&useMatroska=1&audioDelay=0&start=0
```

This request will return a transcoded video directly.

Breakdown of the URL request:
```
/web/${infoHash}/${fileIdx}/${videoQuality}.mp4?token=${userAccessToken}&maxHeight=${maximumVideoHeight}&maxWidth=${maximumVideoWith}&needsAudio=${requiresAudioTranscoded}&needsVideo=${requiresVideoTranscoded}&a=${audioCodec}&v=${videoCodec}&forAudio=${audioTrack}&copyts=${copyTimestamp}&forceTranscode=${forceTranscoding}&useMatroska=${shouldUseMatroska}&audioDelay=${audioDelay}&start=${startTime}
```

- `${infoHash}`: the `infoHash` received from the [starting downloads](https://github.com/jaruba/PowderWeb/wiki/API#starting-downloads) or [list available stream](https://github.com/jaruba/PowderWeb/wiki/API#list-available-streams) API requests
- `${fileIdx}`: the file index of the video in the torrent (starts from `0`), see [getting torrent data](https://github.com/jaruba/PowderWeb/wiki/API#getting-torrent-data) for more information
- `${videoQuality}`: the video quality to transcode to, can be `360p`, `480p`, `720p`, `1080p`, etc.
- `${userAccessToken}`: the user access token that is normally set as the `authorization` header.
- `${maximumVideoHeight}`: the maximum height (in pixels) that the transcoded video should have
- `${maximumVideoWith}`: the maximum width (in pixels) that the transcoded video should have
- `${requiresAudioTranscoded}`: if the audio stream should also be transcoded for the file, can be `0` or `1`
- `${requiresVideoTranscoded}`: if the video stream should also be transcoded for the file, can be `0` or `1`
- `${audioCodec}`: what audio codec to transcode to
- `${videoCodec}`: what video codec to transcode to
- `${audioTrack}`: what audio stream to include in the transcoded version (a video can have multiple audio tracks), starts from `-1` (not set by user)
- `${copyTimestamp}`: if the timestamp should be copied to the transcoded video
- `${forceTranscoding}`: if it should transcode regardless of the other settings (such as `${requiresAudioTranscoded}` or `${requiresVideoTranscoded}`), starts from `-1` (not set by user)
- `${shouldUseMatroska}`: if the Matroska video codec should be used for transcoding
- `${audioDelay}`: the audio delay, can be negative also, set in seconds
- `${startAt}`: start the stream from a specific time, in seconds, set as float