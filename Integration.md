The integration of the screen cast capabilities in your application literally takes 2 lines of code, one line to import the thing, and one line to add it.


```python
1 import qdarkstyle   # optional, but looks nice
2
3 from qtpy import QtWidgets
4 from QScreenCast import ScreenCastToolButton
5
6 class MainWindow(QtWidgets.QMainWindow):

    def __init__(self, app):
        super().__init__()

        # Intitialize the main window
        self.setWindowTitle("Your Main Window Title")
        self.setGeometry(100, 100, 1280, 720)
        # ...

        # Start the initialization of the status bar
        self.statusbar = QtWidgets.QStatusBar(self)

        # Install the Screen Caster in the status bar (to the right)
        self.screenCastToolButton = ScreenCastToolButton(self)
        self.statusbar.addPermanentWidget(self.screenCastToolButton)

        # Finish up the initialization of the main window
        self.setStatusBar(self.statusbar)
        self.show()

app = QtWidgets.QApplication(sys.argv)
app.setStyleSheet(qdarkstyle.load_stylesheet_pyqt5())  # optional
mainWindow = MainWindow()
app.exec_()
```