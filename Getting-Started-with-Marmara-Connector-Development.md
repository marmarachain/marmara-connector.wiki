## Preparing the Development Environment

### Prerequisites

- PYTHON3
- PyQt5
- QT Designer

### Linux

For a system-wide PYQT5 and Designer Installation issue the following commands in the terminal:

```sh
pip install PyQt5

sudo apt-get install qttools5-dev-tools
sudo apt-get install python3-pyqt5
sudo apt-get install pyqt5-dev-tools
```
To work with PyQt5 and Qt Designer through a virtual environment:
```sh
python3 -m venv ./venv
source venv/bin/activate
(venv) $ pip install pyqt5 pyqt5-tools
```