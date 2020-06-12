In general we work toward 100% complience with the recommendations from [YouTube](https://lumen5.com/learn/youtube-video-dimension-and-size/).

# Video
## Sizes (set by application)
  - [X] 240p ➜ 462 x 240 
  - [X] 360p ➜ 640 x 360
  - [X] 480p ➜ 854 x 480
  - [X] 720p ➜ 1280 x 720
  - [X] 1080p ➜ 1920 x 1080 (aka 1K)
  - [X] 1440p ➜ 2560 x 1440 (aka 2K)
  - [X] 2160p ➜ 3840 x 2160 (aka 4K)

## Container : [MP4](https://gstreamer.freedesktop.org/documentation/isomp4/mp4mux.html?gi-language=c#mp4mux:moov-recovery-file)

  - [ ] No Edit Lists (or the video might not get processed correctly)
  - [X] moov atom at the front of the file (Fast Start) ➜ use gst [mp4mux:moov-recovery-file = "MOOV"](https://gstreamer.freedesktop.org/documentation/isomp4/mp4mux.html?gi-language=c#mp4mux:moov-recovery-file)

## Codecs

- Video : H.264
  - [X] Progressive scan (no interlacing) ➜ use gst [x264enc:interlaced=False](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-ugly/html/gst-plugins-ugly-plugins-x264enc.html#GstX264Enc--interlaced)
  - [ ] High Profile
  - [ ] 2 consecutive B frames ➜ [x264enc:bframes=2](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-ugly/html/gst-plugins-ugly-plugins-x264enc.html#GstX264Enc--bframes)
  - [X] [Closed GOP](https://streaminglearningcenter.com/articles/open-and-closed-gops-all-you-need-to-know.html). ([GOP](https://en.wikipedia.org/wiki/Group_of_pictures) of half the frame rate) ➜ use gst [x264enc:intra-refresh = False](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-ugly/html/gst-plugins-ugly-plugins-x264enc.html#GstX264Enc--intra-refresh)
  - [X] [CABAC](https://en.wikipedia.org/wiki/Context-adaptive_binary_arithmetic_coding) ➜ [x264enc:cabac = True](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-ugly/html/gst-plugins-ugly-plugins-x264enc.html#GstX264Enc--cabac)
  - [ ] frame rates not limited ➜ [15 fps](https://www.quora.com/What-is-the-best-frame-rate-FPS-for-screen-captures)
  - [ ] [4:2:0 Chroma subsampling](https://en.wikipedia.org/wiki/Chroma_subsampling#4:2:0)

- Audio : AAC-LC
  - [X] Channels: Stereo or Stereo + 5.1 ➜ use the [stereo](https://gstreamer.freedesktop.org/documentation/audiofx/stereo.html?gi-language=c) element in GStreamer pipeline !
  - [X] Sample rate 96khz or 48khz ➜ use 48kHz ➜ use the [audioresample](https://gstreamer.freedesktop.org/documentation/audioresample/index.html?gi-language=c) element in GStreamer pipeline! 
