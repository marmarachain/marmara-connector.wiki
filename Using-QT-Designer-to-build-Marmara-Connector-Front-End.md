## Prerequisites
- QT Designer 5

================

If you want to improve/change the design, open the **"gui_designer.ui"** file with QT Designer.

The desired development can be made from the opened QT Designer screen.

After the design part is finished, the .ui file should be converted to the python file.

Convert code ui to python:
```sh
pyuic5 -x guiDesigner.ui -o guiDesign.py
```

Then a python file named **"guiDesign.py"** created.

Open the **mainApp.py** file with pycharm.

In the **mainApp.py** file, the file named **"guiDesign.py"** is import. **"Ui_MainWindow"** is extend to the class.

    from guiDesign import Ui_MainWindow  # Import
    
    class MainClassGUI(QMainWindow, Ui_MainWindow): #Extend
    
    def __init__(self, parent=None):
        super(MainClassGUI, self).__init__(parent)
        self.setupUi(self)

In this way, we can reach every feature of the GUI design.

We can try our project with the command below.

```sh
python3 mainApp.py
```