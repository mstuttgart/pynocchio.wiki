If you'd like to contribute, please create a fork and issue pull requests! I am
very open to newcomers, and will need all the help we can get to make the best
comic reader available.

### Get a clone

Fork this repository and make a git clone with follow command:

```bash
git clone https://github.com/youusername/pynocchio.git
```

### Install dependencies

Pynocchio Comic Reader makes use of follow dependencies:

* Python 3.5
* PyQt5

```bash
sudo apt-get install build-essential git python3-dev python3-pip libqt5sql5-sqlite unrar-free
```

Next step, create a python *virtualenv* inside of project directory.


```bash
git clone https://github.com/youusername/pynocchio.git
cd pynocchio
sudo pip install virtualenv
virtualenv -p python3 env 
source env/bin/activate
```

Install Pynocchio requeriments:

```bash
pip install -r requeriments-dev.txt
```

* You will need of Qt Designer to open and edit `.ui` view files and QtLinguist to translate `.ts` files.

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

#### Run Pynocchio

To run Pynocchio, only double-click in `pynocchio-client.py`, run `./pynocchio-client.py` or `python pynocchio-client.py`.

### To Do list:

Please, see this project page [here](https://github.com/orgs/pynocchio/projects/1).

### I found a bug!

Please report any and all bugs using the project issue
tracker. Be as precise as possible so that the bug can be found easier. Thanks!