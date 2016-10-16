If you'd like to contribute, please create a fork and issue pull requests! I am
very open to newcomers, and will need all the help we can get to make the best
comic reader available.

Ps: please, make your work on `develop` branch and send your pull request to `develop` branch to.

### Get a clone

Fork this repo and make a git clone with follow command:

```bash
git clone --recursive https://github.com/youusername/pynocchio.git
```

### Install dependencies

Pynocchio Comic Reader makes use of follow dependencies:

* Python 2.7
* PySide and Qt tools (QtDesigner e QLinguist):


```bash
sudo apt-get install build-essential git cmake libqt4-dev libphonon-dev python2.7-dev libxml2-dev libxslt1-dev qtmobility-dev libqtwebkit-dev pyside-tools qt4-designer qt4-linguist-tools qt4-dev-tools libqt4-sql-sqlite unrar-free
```

Next step, create a python *virtualenv* inside of project directory.


```bash
sudo pip install virtualenv
virtualenv env 
source env/bin/activate
```

Install Pynocchio requeriments:

```bash
pip install -r requeriments-dev.txt
```

* You need of Qt Designer. To open and edit .ui view files and QtLinguist to
translate .ts files.

```bash
sudo apt-get -y install pyside-tools qt4-designer qt4-linguist-tools qt4-dev-tools
```

To compile .ui and qrc files, use follow command:

```bash
python setup.py build_ui
```

* To compile .pro files, please use:

```bash
python setup.py compile_pro
```

New .ui files must be added in `pyuic.json` file.

#### Run Pynocchio

 To run Pynocchio, only double-click in `pynocchio-client.py`, run `./pynocchio-client.py` or `pynocchio-client.py`.

### To Do list:

Please, see this [list](https://github.com/mstuttgart/pynocchio/issues/21).

### I found a bug!

Please report any and all bugs using the project issue
tracker. Be as precise as possible so that the bug can be found easier. Thanks!