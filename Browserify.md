# Using Browserify with videojs-record

## Requirements:
1. Must have [Browserify](http://browserify.org/) installed.  
(can do so by doing `npm install browserify -g`)  
2. Must be running on HTTPS or on localhost.  
  (Can't use `getUserMedia` used by this plugin in chrome from a non-HTTPS domain unless its localhost)

## Steps to take:
1. Add the following to the html file which will have the video recorder:  
 Add these inside the `<head>` tag:  
 `<script src="http://vjs.zencdn.net/5.8.7/video.min.js"></script>`  
 `<script src="https://webrtcexperiment-webrtc.netdna-ssl.com/RecordRTC.js"></script>`  
   
 Add these inside the `<body>` tag:  
 `<video id="myVideo" class="video-js vjs-default-skin"></video>`  
 `<script src="bundle.js"></script>`  
 (Note that `bundle.js` is added AFTER the video tag)  
  
2. Within the same directory, install the required NPM module (which will also install the various dependencies):
   `npm install videojs-record`  

3. Create a `main.js` which will be used to generate the bundled Javascript file using Browserify by adding the following:
  ```javascript
var videojsrecord = require("videojs-record");
var videojs = require("video.js");

var player = videojs("myVideo",
{
    // video.js options
    controls: true,
    loop: false,
    width: 320,
    height: 240,
    plugins: {
        // videojs-record plugin options
        record: {
            image: false,
            audio: true,
            video: true,
            maxLength: 5,
            debug: true
        }
    }
});

// error handling
player.on('deviceError', function()
{
    console.log('device error:', player.deviceErrorCode);
});
player.on('error', function(error)
{
    console.log('error:', error);
});
// user clicked the record button and started recording
player.on('startRecord', function()
{
    console.log('started recording!');
});
// user completed recording and stream is available
player.on('finishRecord', function()
{
    // the blob object contains the recorded data that
    // can be downloaded by the user, stored on server etc.
    console.log('finished recording: ', player.recordedData);
});
  ```
  
4. Now run the Browserify command:  
 `browserify main.js > bundle.js`