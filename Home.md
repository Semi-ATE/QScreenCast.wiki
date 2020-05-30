The [QScreenCast](https://github.com/nerohmot/QScreenCast) package is initially created as a "[Screen Caster](https://en.wikipedia.org/wiki/Screencast)" for the [Spyder-IDE](https://www.spyder-ide.org/) (probably from V5 onward) hosted on [GitHub](https://github.com/spyder-ide/spyder) however, as the whole functionality is located behind a single [Qt5](https://www.qt.io/company) [QToolButton](https://doc.qt.io/qt-5/qtoolbutton.html), it is very easy for 3th party applications (written in [Python](https://www.python.org/)) to add these screen casting capabilities too!

As the name suggests, we relay heavily on Qt for screen- and audio grabbing. (I am actually wondering why "[The Qt Company](https://www.qt.io/company)" doesn't provide this functionality as a widget ... hint for [Qt6](https://www.qt.io/blog/2019/08/07/technical-vision-qt-6)?)

We will not be pinned to either [PyQt](https://wiki.python.org/moin/PyQt) or [PySide](https://wiki.qt.io/Qt_for_Python), instead we use the [qtpy](https://github.com/spyder-ide/qtpy) abstraction layer, and you should too to avoid possible licensing (compatibility) issues preemptively. 😋

It turns out, that a given [Qt5](https://doc.qt.io/qt-5/qt5-intro.html) python-binding-package version doesn't implement <ins>**the same things**</ins> for [Windows](https://www.microsoft.com/en-us/windows), [Linux](https://www.linux.org/) and [macOS](https://www.apple.com/macos), at least for PyQt5 that is, PySide2 remains to be seen ...

|  Qt  | Python-bindings | channel | Windows | Linux | macOS |
| :--- | :--- | :---  | :---: | :---: | :---: |
|   | pyqt == 5.9.2 | [anaconda](https://docs.anaconda.com/anaconda/packages/py3.8_win-64/)<br>[conda-forge]()<br>[pip]()    |     |     |     |
|    |  |     |     |     |     |
|    |  |     |     |     |     |

| Qt | 5.9.2 | 5.12.3 | 5.14 | 5.15 |
|:----:|:------:|:-------:|:-------:|:-------:|
| **Channel** | anaconda | conda-forge | PIP | N/A |
|Windows| ✗¹ | ✓ | ✓ | ? |
|Linux| ✗ | ?¹ | ?² | ? |
|MacOS| ✗ | ? | ? | ? |

²³

Notes:
  * ✗ : does not work
  * ✓ : works
  * ? : not tested yet
  * ✗¹ : Complaining about availability of QMultiMedia, we need that to record the audio
  * ?¹ : Not complaining about QMultiMedia but complaining about codecs ... need to see if I can install the codecs.
  * ?² : We got it to work in the past, but can no longer reproduce ... (ask Abdu)
