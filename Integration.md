The integration of the screen cast capabilities in your application literally takes 3 lines of code:
  1. One line to import the thing (Line#4)
  2. One line to instantiate the thing (Line#20)
  3. One line to add it to the status bar (Line#21)

```python
1  import qdarkstyle   # optional, but looks nice
2
3  from qtpy import QtWidgets
4  from QScreenCast import ScreenCastToolButton
5
6  class MainWindow(QtWidgets.QMainWindow):
7
8     def __init__(self, app):
9         super().__init__()
10 
11        # Intitialize the main window
12        self.setWindowTitle("Your Main Window Title")
13        self.setGeometry(100, 100, 1280, 720)
14        # ...
15
16        # Start the initialization of the status bar
17        self.statusbar = QtWidgets.QStatusBar(self)
18
19        # Install the Screen Caster in the status bar (to the right)
20        self.screenCastToolButton = ScreenCastToolButton(self)
21        self.statusbar.addPermanentWidget(self.screenCastToolButton)
22
23        # Finish up the initialization of the main window
24        self.setStatusBar(self.statusbar)
25        self.show()
26
27 app = QtWidgets.QApplication(sys.argv)
28 app.setStyleSheet(qdarkstyle.load_stylesheet_pyqt5())  # optional
29 mainWindow = MainWindow()
30 app.exec_()
```