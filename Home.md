The QScreenCast package is initially created as a "Screen Caster" for the [Spyder-IDE](https://www.spyder-ide.org/) hosted on [GitHub](https://github.com/spyder-ide/spyder) however, as the whole functionality is located behind a single [Qt5](https://www.qt.io/company) [QToolButton](https://doc.qt.io/qt-5/qtoolbutton.html), it is very easy for 3th party applications to add screen casting capabilities too!

As the name suggests, we relay heavily on Qt for screen- and audio grabbing. (I am actually wondering why "[The Qt Company](https://www.qt.io/company)" doesn't provide this functionality as a widget ... hint for [Qt6](https://www.qt.io/blog/2019/08/07/technical-vision-qt-6) 😇)

We will not be pinned to either PyQt or [PySide](https://wiki.qt.io/Qt_for_Python), instead we use the [qtpy](https://github.com/spyder-ide/qtpy) abstraction layer, and you should too to avoid possible licensing issues. 😋

It turns out, that a given [Qt5](https://doc.qt.io/qt-5/qt5-intro.html) python package version doesn't implement <ins>**the same things**</ins> for [Windows](https://www.microsoft.com/en-us/windows), [Linux](https://www.linux.org/) and [macOS](https://www.apple.com/macos). 