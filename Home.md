The [QScreenCast](https://github.com/nerohmot/QScreenCast) package is initially created as a no-nonsense easy-to-use [Screen Caster](https://en.wikipedia.org/wiki/Screencast) for the [Spyder-IDE](https://www.spyder-ide.org/) (>=V5) hosted on [GitHub](https://github.com/spyder-ide/spyder) however, as the whole functionality is located behind a single [Qt5](https://www.qt.io/company) [QToolButton](https://doc.qt.io/qt-5/qtoolbutton.html), it is very easy for 3ʳᵈ party applications (written in [Python](https://www.python.org/)) to add these screen casting capabilities too!

As the name suggests, we relay heavily on Qt for screen- and audio grabbing. (I am actually wondering why "[The Qt Company](https://www.qt.io/company)" doesn't provide this functionality as a widget ... I mean in Qt itself ... hint for [Qt6](https://www.qt.io/blog/2019/08/07/technical-vision-qt-6)?)

We will not be pinned to either [PyQt](https://wiki.python.org/moin/PyQt) or [PySide](https://wiki.qt.io/Qt_for_Python), instead we use the [qtpy](https://github.com/spyder-ide/qtpy) abstraction layer to avoid [possible licensing compatibility issues](https://www.learnpyqt.com/blog/pyqt5-vs-pyside2/) preemptively. 😋

It turns out, that a given [Qt5](https://doc.qt.io/qt-5/qt5-intro.html) python-binding-package version doesn't implement <ins>**the same things**</ins> for [Windows](https://www.microsoft.com/en-us/windows), [Linux](https://www.linux.org/) and [macOS](https://www.apple.com/macos), at least for PyQt5 that is, PySide2 remains to be seen ...

It is kind of important that we get these 'ducks' in a row, so that the functionality works cross-platform.

|  Qt  | Python-binding | Python | channels | Windows | Linux | macOS |
|:---- |:----:|:----:|:----:|:----:|:----:|:----:|
| 5.9.2  | pyqt == 5.9.2 | | [anaconda](https://docs.anaconda.com/anaconda/packages/py3.8_win-64/)<br>[conda-forge]()<br>[pip]() | ⛔¹  | ⛔¹ | ⛔¹ | 
| 5.12.3 | pyqt == 5.12.3 | | [conda-forge]()<br>[pip]() | ? | ⛔² | ? |
| 5.13.1 | pyside2 == 5.13.1 | | [conda-forge]()<br>[pip]() | ? | ? | ? |
| 5.14.2 | pyqt == 5.14.2 | | [pip]()    | ? | ? | ✅³ |
| 5.15.0 | pyside2 == 5.15.0 | [pip]() | | ? | ? | ? |

Legend:
  - ¹ : QMultimedia not available
  - ² : QMediaRecorder::FormatError : Not compatible codecs and container format.
  - ³ : Tested with pre-5α (bootstraped)
  - ⛔ : Doesn't work
  - ✅ : Works
