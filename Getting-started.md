# Getting started

This page summarize the steps needed to get started with pyQode

## Installing pyqode core

To develop a pyqode application, you at least need to install [pyqode.core](htpps://github.com/pyQode/pyqode.core).

```bash
$ pip install pyqode.core
```

Note: if you want to install pyQode for python3 on Linux, use ``pip3`` instead of ``pip``.

## Installing language support packages

Install any additional language support package that you need using pip.

The following languages are supported:

- Python [pyqode.python](htpps://github.com/pyQode/pyqode.core)
- JSON [pyqode.json](htpps://github.com/pyQode/pyqode.json)
- COBOL [pyqode.cobol](htpps://github.com/pyQode/pyqode.cobol)

E.g., to install support for *Python* and *JSON*, you would run:

```
$ pip install pyqode.python pyqode.json
```

## Hello world

Here is a simple hello world example. If you want more examples, checkout the ``examples`` directory of each packages.

```python
import sys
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