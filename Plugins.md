Plugins
-------

videojs-record supports third-party libraries to add more features.

- [Converter](#converter)
    - [ts-ebml](#ts-ebml)
    - [ffmpeg.js](#ffmpegjs)
- [Video](#video)
    - [webm-wasm](#webm-wasm)
- [Audio](#audio)
    - [opus-recorder](#opus-recorder)
    - [libvorbis.js](#libvorbisjs)
    - [vmsg](#vmsg)
    - [lamejs](#lamejs)
    - [recorder.js](#recorderjs)

***

## Converter

It's possible to process and convert the recorded data in the browser using the
following plugins.

### ts-ebml

[ts-ebml](https://github.com/legokichi/ts-ebml) is a EBML encoder and decoder for creating seekable webm files,
by injecting metadata like duration.

Include the `videojs.record.ts-ebml.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.ts-ebml.js"></script>
```

And specify the `ts-ebml` `convertEngine` option.

Check out the ts-ebml example ([demo](https://collab-project.github.io/videojs-record/examples/video-only-ebml.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/video-only-ebml.html)).

### ffmpeg.js

[ffmpeg.js](https://github.com/Kagami/ffmpeg.js) provides [FFmpeg](http://ffmpeg.org) builds ported to JavaScript using the Emscripten project, optimized for in-browser use.

Include the `videojs.record.ffmpegjs.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.ffmpegjs.js"></script>
```

And configure the `ffmpeg.js` `convertEngine`. For example:
```javascript
record: {
    audio: true,
    video: false,
    maxLength: 20,
    debug: true,
    convertEngine: 'ffmpeg.js',
    // convert recorded data to MP3
    convertOptions: ['-f', 'mp3', '-codec:a', 'libmp3lame', '-qscale:a', '2'],
    // specify MP3 output mime-type
    pluginLibraryOptions: {
        outputType: 'audio/mp3'
    },
    // use MP4 encoding worker (H.264 & AAC & MP3 encoders)
    convertWorkerURL: '../../node_modules/ffmpeg.js/ffmpeg-worker-mp4.js'
    // or use WebM encoding worker (VP8 & Opus encoders)
    // convertWorkerURL: '../../node_modules/ffmpeg.js/ffmpeg-worker-webm.js'
}
```

Check out the ffmpeg.js example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-ffmpegjs.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-ffmpegjs.html)).

***

## Video

RecordRTC is the default video recording library but there is also support
for other video libraries.

### webm-wasm

[webm-wasm](https://github.com/GoogleChromeLabs/webm-wasm) creates WebM recordings in JavaScript using libwebm (compiled using WebAssembly).

Include the `videojs.record.webm-wasm.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.webm-wasm.js"></script>
```

And specify the `webm-wasm` `videoEngine`, `videoWorkerURL` and `videoWebAssemblyURL` options.

Check out the video-only webm-wasm example ([demo](https://collab-project.github.io/videojs-record/examples/video-only-webm-wasm.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/video-only-webm-wasm.html)).

***

## Audio

RecordRTC is the default audio recording library but there is also support
for other audio libraries.

### opus-recorder

[opus-recorder](https://github.com/chris-rudmin/Recorderjs) provides a Javascript
implementation of PCM to Opus encoder and exports it into an Ogg container.
opus-recorder is currently only supported when recording audio-only.

Include the recorder.js script (instead of RecordRTC.js) and place it before
any other scripts:

```html
<script src="recorder.js"></script>
```

And include the `videojs.record.opus-recorder.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.opus-recorder.js"></script>
```

And specify the `opus-recorder` `audioEngine` and `audioWorkerURL` options. Use the `pluginLibraryOptions` option to specify optional settings for the opus-recorder library. For example:

```javascript
pluginLibraryOptions: {
    monitorGain: 0.4,
    originalSampleRateOverride: 16000
}
```

Check out the audio-only Opus example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-opus.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-opus.html)).

### libvorbis.js

Microphone recordings can result in large audio files, especially when there is no native
support for other audio formats (.ogg for example) in the browser (like Chrome).

[libvorbis.js](https://github.com/Garciat/libvorbis.js) provides a Javascript
implementation of a PCM to Ogg Vorbis encoder and you can choose to use this
instead of RecordRTC. libvorbis.js is currently only supported when recording
audio-only.

Include the libvorbis.js library (instead of RecordRTC.js) and place it before
any other scripts:

```html
<script src="libvorbis.min.js"></script>
```

Also include the `videojs.record.libvorbis.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.libvorbis.js"></script>
```

And use `libvorbis.js` for the `audioEngine` option.

Check out the audio-only Ogg example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-ogg.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-ogg.html)).

### vmsg

[vmsg](https://github.com/Kagami/vmsg) provides a WebAssembly version of LAME, a fast
and lightweight MP3 encoder. vmsg is currently only supported when recording audio-only.

Include the `videojs.record.vmsg.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.vmsg.js"></script>
```

And specify the `vmsg` `audioEngine` and `audioWorkerURL` options. Use the `pluginLibraryOptions` option to specify optional settings for the vmsg library. For example:

```javascript
pluginLibraryOptions: {
    shimURL: '/static/js/wasm-polyfill.js',
    pitch: 1
}
```

Check out the audio-only MP3 example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-mp3.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-mp3.html)).

### lamejs

[lamejs](https://github.com/zhuker/lamejs) provides a Javascript
implementation of a PCM to MP3 encoder and you can choose to use this
instead of RecordRTC. lamejs is currently only supported when recording
audio-only.

Include the `videojs.record.lamejs.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.lamejs.js"></script>
```

Enable lamejs by specifying the `lamejs` `audioEngine` and the `audioWorkerURL` options.

Check out the audio-only MP3 example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-lamejs.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-lamejs.html)).

### recorder.js

[recorder.js](https://github.com/mattdiamond/Recorderjs) is another plugin for
recording/exporting PCM output of Web Audio API nodes, similar to RecordRTC.
recorder.js is currently only supported when recording audio-only.

Include the recorder.js library (instead of RecordRTC.js) on the page:

```html
<script src="recorder.js" async></script>
```

And include the `videojs.record.recorderjs.js` plugin:

```html
<script src="dist/videojs.record.js"></script>
<script src="dist/plugins/videojs.record.recorderjs.js"></script>
```

And specify the `recorder.js` `audioEngine` option.

Check out the audio-only recorder.js example ([demo](https://collab-project.github.io/videojs-record/examples/audio-only-recorderjs.html) / [source](https://github.com/collab-project/videojs-record/blob/master/examples/plugins/audio-only-recorderjs.html)).