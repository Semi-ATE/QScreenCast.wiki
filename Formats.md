In general we work toward 100% complience with the recommendations from [YouTube](https://lumen5.com/learn/youtube-video-dimension-and-size/).

# Video
## Sizes
  - [✓] 240p ➜ 462 x 240 
  - [✓] 360p ➜ 640 x 360
  - [✓] 480p ➜ 854 x 480
  - [✓] 720p ➜ 1280 x 720
  - [✓] 1080p ➜ 1920 x 1080 (aka 1K)
  - [✓] 1440p ➜ 2560 x 1440 (aka 2K)
  - [✓] 2160p ➜ 3840 x 2160 (aka 4K)

## Container
  - [✓] MP4
  - [ ] No Edit Lists (or the video might not get processed correctly)
  - [ ] moov atom at the front of the file (Fast Start)

## Codec
  - [✓] H.264
  - [ ] Progressive scan (no interlacing)
  - [ ] High Profile
  - [ ] 2 consecutive B frames
  - [ ] Closed GOP. GOP of half the frame rate.
  - [ ] CABAC
  - [ ] Variable bitrate. No bitrate limit required, though we offer recommended bit rates below for reference
  - [ ] Chroma subsampling: 4:2:0

## Frame Rates
Relatively high frame rates (>24 fps) are suggested ... for video with lot's of movement all over the place this 
makes sense, however for screen casting purposes

recommendations ...
asdfk