# Improvements to QScreenCast

<ins>1. Do the grabbing of audio & video in a separate PROCESS ([QProcess](https://doc.qt.io/qt-5/qprocess.html#details)?)</ins>

This will make the grabbing much less dependent of the 'business' of the main application.

<ins>2. Find a way, not to write each frame to disk while recording.</ins>

The idea here is that saving to disk is introducing more time jitter between the frames than we already have, we thus would like a new frame to be immediately appended to the video stream. Ideally this stream doesn't have a fixed frame rate but a 'time since last frame'. We could maybe, to finish the process, pass the 'variable frame rate' video file through a codec to make it 'fixed frame rate' ... (while we append the audio ?)

<ins>3. asdf</ins>

# Things worth investigating

<ins>1. Can we use [QtCore.Signal](https://doc.qt.io/qtforpython/PySide2/QtCore/Signal.html) to communicate with [QProcess](https://doc.qt.io/qt-5/qprocess.html#details)?</ins>

If so, [spyder](https://github.com/spyder-ide/spyder) can emit signals for:

  - Screen re-positioning
  - ScreenCast start
  - ScreenCast stop

And the ScreenCast Process can connect to these signals 😋

<ins>2. Use python bindings to FFmpeg instead of running a command in a sub-process</ins>

* [ffmpeg-python on PyPi](https://pypi.org/project/ffmpeg-python/)
* [ffmpeg-python on GitHub](https://github.com/kkroening/ffmpeg-python)

<ins>3. Maybe use [gstreamer](https://gstreamer.freedesktop.org/) as an alternative for [FFmpeg](https://ffmpeg.org/)?</ins> (lots of potential !!!)
* links
  * [gstreamer documentation](https://gstreamer.freedesktop.org/documentation)
  * [Taking a Screencast With Gstreamer](https://fredmanglis.me.ke/blog/gnome-screencast-xwinfo.html)
  * [cpp example](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/qt-gstreamer/html/examples_2recorder_2main_8cpp-example.html)
  * [pygst-tutorial](https://brettviren.github.io/pygst-tutorial-org/pygst-tutorial.html)
* Youtube video's
  * [Using GStreamer](https://www.youtube.com/watch?v=ZphadMGufY8)
  * [Introduction To Gstreamer with Rand Graham](https://www.youtube.com/watch?v=am_0vlQpJgE)
  * [GStreamer 1.16 and beyond](https://www.youtube.com/watch?v=ETvJGznBAOM) by [Tim-Philipp Müller](https://gitlab.freedesktop.org/tpm)
  * [Desktop Screencast using a Gstreamer PIPELINE - H264 60 frames/second with HiFi OPUS STEREO AUDIO](https://www.youtube.com/watch?v=Y-gijzJI8YI)
  * [GStreamer QT plugin for graphics rendering | GstQtOverlay](https://www.youtube.com/watch?v=jN38hLtoJAM)
* repo's
  * [GStreamer repo](https://gitlab.freedesktop.org/gstreamer/gstreamer) on GitLab
  * official [python bindings](https://gitlab.freedesktop.org/gstreamer/gst-python) on GitLab
  * unofficial [python bindings](https://github.com/GStreamer) mirror on GitHub
  * [bindings for Qt](https://gstreamer.freedesktop.org/bindings/qt.html)
  * [vokoscreenNG](https://github.com/vkohaupt/vokoscreenNG) uses `Qt` and `gstreamer`, programmed in C++
* Gits
  * [moozer](https://gist.github.com/moozer/32470668329c697f22aa)
  * [Dan Siemon](https://www.coverfire.com/archives/2015/11/14/creating-a-screencast-with-audio-in-linux/)
  * [gnome-screen-cast.py](https://gitlab.gnome.org/snippets/15)