This page summarize the steps needed to get started with pyQode

## Installation

To develop a pyqode application, you at least need to install [pyqode.core](htpps://github.com/pyQode/pyqode.core).

```bash
$ pip install pyqode.core
```

Note: if you want to install pyQode for python3 on Linux, use ``pip3`` instead of ``pip``.

## Language support

Install any additional language support package that you need using pip.

The following languages are supported:

- Python: [pyqode.python](htpps://github.com/pyQode/pyqode.core)
- JSON: [pyqode.json](htpps://github.com/pyQode/pyqode.json)
- COBOL: [pyqode.cobol](htpps://github.com/pyQode/pyqode.cobol)

E.g., to install support for *Python* and *JSON*, you would run:

```bash
$ pip install pyqode.python pyqode.json
```

## Hello world

pyQode is a client/server API. You need to write both a backend script (or use the default one) and a frontend (GUI) script. 

This example will walk you through the steps needed to setup a backend script and a custom CodeEditor widget.

### Backend

All you have to do is to configure the server script (sys.path, workers,...) and call pyqode.core.backend.serve_forever()

```python
from pyqode.core import backend

if __name__ == '__main__':
    # configure the code completion providers, here we just use a basic one
    backend.CodeCompletionWorker.providers.append(
        backend.DocumentWordsProvider())
    backend.serve_forever()
```

### Frontend

All you have to do is:

- create a pyqode.core.api.CodeEdit
- start the backend process
- configure CodeEdit
- open a file or set some text
- run the Qt main loop

```python
import sys
# here, you might want to set the QT_API to use if you don't want to rely 
# on automatic detection. Valid values are: ['pyqt5', 'pyqt4', 'pyside']
# import os; os.environ['QT_API'] = 'pyside'  # in 
from pyqode.core import api
from pyqode.core import modes
from pyqode.core import panels
from pyqode.qt import QtWidgets


if __name__ == "__main__":
    app = QtWidgets.QApplication(sys.argv)

    # create editor and window
    window = QtWidgets.QMainWindow()
    editor = api.CodeEdit()
    window.setCentralWidget(editor)

    # start the backend as soon as possible
    editor.backend.start('server.py')

    # append some modes and panels
    editor.modes.append(modes.CodeCompletionMode())
    editor.modes.append(modes.PygmentsSyntaxHighlighter(editor.document()))
    editor.modes.append(modes.CaretLineHighlighterMode())
    editor.panels.append(panels.SearchAndReplacePanel(),
                      api.Panel.Position.BOTTOM)

    # open a file
    editor.file.open(__file__)

    # run
    window.show()
    app.exec_()
```

Note that this example is using the pyqode.qt shim (it will use PyQt5 by default and fallback to PyQt4 or PySide if none of them could be imported). If you need to use one specific API, just set the ``QT_API`` environment variable to ``pyqt4`` or ``pyside`` **before** importing any pyqode package.

There are more examples available in the *examples* directory of each package.

##Qt bindings selection

The first thing to do when using pyQode is to specify the Qt bindings you want 
to use in your application (unless you want to write an application that can run on any 
version and rely on the automatic discovery of the available bindings).

By default, pyQode will try to use PyQt5 and will fallback to PyQt4 or PySide in case of import errors. You can enforce the use of a specific bindings by setting up the ``QT_API`` environment variable.

For example, to use PySide:

```python
import os
os.environ['QT_API'] = 'PySide'
from pyqode.qt import QtCore, QtGui, QtWidgets
print('Qt version:%s' % QtCore.__version__)
print(QtCore.QEvent)
print(QtGui.QPainter)
print(QtWidgets.QWidget)
```

## Changing editor style and properties

Style, properties and action shortcuts are defined as simple python
[properties](https://docs.python.org/2/library/functions.html#property) that 
you can directly access to configure the editor.

For example:

```python
# change color scheme
code_editor.modes.get(PygmentsSyntaxHighlighter).pygments_style = 'monokai'
# change property
code_editor.show_white_spaces = True
# change action shortcut
code_editor.action_duplicate_line.setShortcut('Ctrl+Shift+Down')
```

There is no mechanism for serializing properties to a file or to load a keymap because
we believe those features are very specific to an application (some will want to use 
json in an appdata folder other will want to use QSettings, others don't care about that at all or just want to expose a few options and not all,....).

#### [[Next: Advanced topics >>|Advanced-topics]]
