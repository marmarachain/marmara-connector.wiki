## Preparing the Development Environment

### Prerequisites

- PYTHON3
- PyQt5
- QT Designer
- pip library with latest version

### Linux

Make sure that the OS is up to date and upgraded:
```sh
sudo apt-get update
sudo apt-get upgrade
```

Install tools required to build dependencies:
```sh
sudo apt install git python3-pip python3-venv
```
Clone the repository to a desired location on the local machine:

```sh
git clone https://github.com/marmarachain/marmara-connector.git
``` 

For a system-wide PYQT5 and Designer Installation issue the following commands in the terminal:

```sh
pip3 install pyqt5==5.9.2
sudo apt-get install qttools5-dev-tools
sudo apt-get install python3-pyqt5
sudo apt-get install pyqt5-dev-tools
```

To work with a virtual environment on the project, issue the following commands outside the working directory of the project:
```sh
python3 -m venv venv
source venv/bin/activate
pip install pip==21.0.1
pip install -r requirement-libs-version
```

In order to run the project, run ```mainApp.py``` under /src/main/python/ directory:
```sh
python3 mainApp.py
```

