This page covers advanced topics:

## General considerations for creating a mode/panel

In this example, we will see how to extend pyQode with new modes and panels,
covering the creation of a new mode/panel from scratch and from an existing one.

pyQode tends to prefer composition over inheritance, that's why you should
create a new mode/panel whenever you want to extends the functionality of
CodeEdit.

You do that by subclassing `pyqode.core.api.Mode` or `pyqode.core.api.Panel` (or a 
more specific Mode such as the ``SyntaxHighlighterMode``)

There are a few methods that are interesting to override:

* **on_state_changed** :

  This method is called when the mode/panel is disabled/enabled.
  *It is guarantied to be called when the mode/panel is installed on an
  editor instance.*

  Typically you use this method to connect/disconnect to/from the editor's
  signals:

  ```python
  def on_state_changed(self, state):
      super(MyMode, self)._onStateChanged(state)
      if state:
          pass 
          # connect to editor's signals, e.g.:
          self.editor.cursorPositionChanged.connect(self.myMethod)
      else:
          pass 
          # diconnect from the editor's signals, e.g.:
          self.editor.cursorPositionChanged.disconnect(self.myMethod)
   ```

* **on_install**:

     This method is called when the mode is installed on CodeEdit.

## Simple modes and panels

Here some code templates that you can use as a starting point to create
modes and panels:

### Mode:

```python
from pyqode.core import api

class MyMode(api.Mode):

    def on_install(self, editor):
        super().on_install(editor)
        # initialise some stuff here
        pass

    def on_state_changed(self, state):
        super().on_state_changed(state)
        if state:
            pass  # mode enabled, time to connect to signals
        else:
            pass  # mode disabled, time to disconnect from signals
```

### Panel:

```python
from pyqode.core import api


class MyPanel(api.Panel):

    def __init__(self):
        super().__init__()
        # setup your ui here (you may use ui designed in Qt Designer)
        pass

    def on_install(self, editor):
        super().on_install(editor)
        # initialise some stuff here
        pass

    def on_state_changed(self, state):
        super().on_state_changed(state)
        if state:
            pass  # mode enabled, time to connect to signals
        else:
            pass  # mode disabled, time to disconnect from signals
```

## Code checker modes (linters)

pyQode already have a mode to help you write code checker modes (linters): `pyqode.core.modes.CheckerMode`

To create a new checker mode, simply subclass `pyqode.core.modes.CheckerMode` and
give it the checker function that should be run the analysis. The analysis will run on the
backend process while the user is typing (actually as soon as the editor is idle)

Here is a typical implementation of a custom checker mode:

```python

from pyqode.core import modes


def run_my_linter(q, code, filePath, fileEncoding):
    """
    This function is run by the backend process to lint some code

    :param code: The code to check
    :param filePath: the file path of the source code
    :param fileEncoding: the file encoding of the source code
    """
    messages = []
    # objects must be json serialisable (i.e. primitives)
    messages.append(("A warning", 1, 10))
    messages.append(("An error", 2, 17))
    # pass the results to the parent process
    return messages


class MyCheckerMode(modes.CheckerMode):

    def __init__(self):
        super().__init(run_my_linter, clear_on_request=False)
```

## Code completion modes

The code completion mode is a flexible mode that provides a list of code
completions to the user. The list of completion is made up by collecting the
completions provided by a series of providers (that operation is performed on the backend).

The only step required to add code completion support for your favorite language is to implement a
new `CodeCompletionProvider` that returns a list of suggestions and set it on
`pyqode.core.backend.CodeCompletionWorker`.

Here is the interface you must implement for a new code completion provider::

```python
class Provider(object):
    """
    This class describes the expected interface for code completion
    providers.

    You can inherit from this class but this is not required as long as you
    implement a ``complete`` method which returns the list of completions
    and have the expected signature::

        def complete(self, code, line, column, path, encoding, prefix):
            pass

    """

    def complete(self, code, line, column, path, encoding, prefix):
        """
        Returns a list of completions.

        A completion is dictionary with the following keys:
            - 'name': name of the completion, this the text displayed and
               inserted when the user select a completion in the list
            - 'icon': an optional icon file name
            - 'tooltip': an optional tooltip string

        :param code: code string
        :param line: line number (0 based)
        :param column: column number (0 based)
        :param path: file path
        :param encoding: file encoding
        :param prefix: completion prefix (text before cursor)

        :returns: A list of completion dicts as described above.
        :rtype: list
        """
        raise NotImplementedError()
```

To set it on the worker, just add the following lines to your backend server
script:

```python
from pyqode.core import backend

backend.CodeCompletionWorker.providers.append(
    MyProvider())
```

## Syntax highlighter mode

pyQode makes extensive use of [QSyntaxHighlighter](http://qt-project.org/doc/qt-4.8/qsyntaxhighlighter.html) for various purposes, sometimes completely different from syntax highlighting. E.g. we use it to perform code folding detection.

To create a new syntax highlighter, you **must subclass** `pyqode.core.api.SyntaxHighlighter` and **override** ``highlight_block`` (instead of ``highlightBlock``!)

For a complete real life example, see [pyqode.python.modes.PythonSH](https://github.com/pyQode/pyqode.python/blob/master/pyqode/python/modes/sh.py#L100) or [pyqode.json.modes.JSONSyntaxHighlighter](https://github.com/pyQode/pyqode.json/blob/master/pyqode/json/modes/sh.py#L41)

*Warning: You cannot just create your own QSyntaxHighlighter as you would do
with a simple QPlainTextEdit because this will break code folding!*

*Starting from version 2.1, native highlighters may use a Pygments styles
instead of hard-coding their color values.*

## Code folding

The code folding panel draw fold triggers and highlight fold-able scopes.

The fold level detection is performed by a `pyqode.core.api.FoldDetector` during the 
highlighting of a QTextBlock.

To add code folding support for a new language, sublass FoldDetector and
implements the following method:

```python
def detect_fold_level(self, prev_block, block)
```

The idea is to associate a fold level with each block (forming a sort of implicit fold tree). 
This fold tree is then used by the folding panel to draw the triggers and highlight their
scopes.

There is a folding API that you can use to easily manipulate the fold tree:
[FoldScope](https://github.com/pyQode/pyqode.core/blob/master/pyqode/core/api/folding.py#L148)

Note: Due to performances issues, we do not store fold data in the block
      user data, instead we store all those information as a bit-mask
      combination inside the block user state.

## Designer plugins

pyQode comes with a mechanism to quickly create Qt designer plugins and most
of the widgets already have their own plugin.

To use the existing pyQode plugins you need to use the [pyqode.designer](https://github.com/pyQode/pyqode.designer) startup
script. This scripts discovers all installed pyqode plugins using pkgconfig and
starts Qt Designer with the correct plugins path.

A pyQode Qt Designer is a Qt designer plugin but also a setuptools plugin (
using the entry points mechanism).

This section will tell you how to create your own Designer plugin and make it
available to the startup script.

For that you need to create a python module for you plugin following this
scheme (example for the Python code edit, from pyqode.python):

```python 
from pyqode.python.code_edit import PyCodeEdit
from pyqode.core.designer_plugins import WidgetPlugin


class PyCodeEditPlugin(WidgetPlugin):
    def klass(self):
        return PyCodeEdit

    def objectName(self):
        return 'pyCodeEdit'
```

Now that you have a script you must install it as a **pyqode_plugins**.
To do that, you just have to append an entrypoint to your setup.py:

```python

setup(
    ...
    entry_points={'pyqode_plugins':
                  ['your_plugin_module = your_package.your_plugin_module']},
    ...
)
```

**It is important that your plugin module file name ends up with
``plugin``.** See [this document](http://pyqt.sourceforge.net/Docs/PyQt5/designer.html#writing-qt-designer-plugins) for more information about QtDesigner
plugins.

#### [[Next: Getting involved >>|Getting-involved]]