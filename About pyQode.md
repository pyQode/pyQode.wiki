## What is pyQode

pyQode is a *flexible source code editor widget/framework* for PyQt/PySide applications. **pyQode is a library, not an IDE**. *You can see it as an alternative to [QScintilla](http://www.riverbankcomputing.com/software/qscintilla/intro).*

## Scope

The goal of pyQode is to provide a simple API for building specialised source code editor widgets that you can easily integrate into a PyQt/PySide application.

pyQode targets both IDE writers and people who would like to integrate a simple but smart script editor to their application.

## Design & philosophy

We don't believe in a universal code editor widget that can support virtually any programming language from scratch. Instead, we believe that one should make it's own widget specifically tailored to support **one** language. 

pyQode gives you a flexible framework that you can build upon to make your ideal code editor widget for your language of choice. In addition to this core framework, we also provide a series of specialized frameworks (at the moment we have support for python, json and cobol but many more will come in the future).

We made the framework very flexible and versatile by introducing the concept of modes and panels. Modes (and panels) are editor extension that you can install on a code editor widget to modify or improve its behaviour or its appearance. Modes (and panels) can be added/removed on the fly, letting you choose the exact set of features you want for a code editor widget.

## Project organization

Supporting many programming languages means using a lots of dependencies (linters, code completion engines,...). Sometimes you just want to use pyqode for one specific language but don't care about support for other languages (and their dependencies).

That's why we decided to split the pyQode projects into multiple sub-projects (generally there is one sub-project per programming language).

To keep a clean and pythonic package tree, we decided to use the concept of [namespace package](http://legacy.python.org/dev/peps/pep-0382/). This means that all packages you install will appear under the ``pyqode`` namespace.

Here are the main sub-projects:

* [pyqode.core](https://github.com/pyQode/pyqode.core): core framework (also provides a generic code edit usually used as a fallback editor)
* [pyqode.python](https://github.com/pyQode/pyqode.python): adds python support
* [pyqode.json](https://github.com/pyQode/pyqode.json): adds JSON support
* [pyqode.cobol](https://github.com/pyQode/pyqode.cobol): adds COBOL support
* [pyqode.qt](https://github.com/pyQode/pyqode.qt): a shim library that provides supports PyQt4, PyQt5 and PySide.

## Supported languages

Here is the list of supported languages (a support language is a language for which we provide a specialised editor):

- Python
- JSON
- Cobol

It is worth noting that [pyqode.core](https://github.com/pyQode/pyqode.core) provides a generic code editor
that can be used as a fallback when there is no specialised editor for the given language.


## Features

Here is the list of the core features (the features you will get for any language):

- works with python 2 (>= 2.7) and python 3 (>= 3.2)
- support multiple frontends: PyQt5, PyQt4 and PySide
- simple widget based on QPlainTextEdit
- easily customisable (modes and panels)
- native look and feel close to Qt creator
- built-in modes and panels (line number, code completion,
  syntax highlighting, code folding,...)
- Qt Designer plugin
- client/server architecture for smooth, non-blocking UI
- a generic code editor with pygments syntax highlighting and a code completion
  engine based on the words found in the document.
- a complete list of generic features that you can use to make a specialised editor:
  - code completion
  - code folding
  - syntax highlighter
  - line number area
  - markers area (e.g. for displaying breakpoints)
  - easy integration of linters throught the CheckerMode
  - search and replace in file
  - API for manipulating text and code folding programmatically
- a collection of powerful helper widgets such as a splittable tab widget, an interactive
  console for running user programs interactively or a wrapper for executing console applications
  with a prompt after the program finished...

Additionally- support multiple frontend: PyQt5, PyQt4 and PySide
- simple widget based on QPlainTextEdit
- easily customisable (modes and panels)
- native look and feel close to Qt creator
- builtin modes and panels (line number, code completion,
  syntax highlighting, code folding,...)
- Qt Designer plugin
- client/server architecture for smooth, non-blocking UI.

In addition to these features, specialised editors (such as pyqode.python) usually adds a more powerful completion engine and syntax highlighters as well as syntax checkers and so on.

## Caveats

pyQode is using the Qt Text API (QTextDocument, QPlainTextEdit). The API is really nice and let us implement almost anything we wanted but it has a few limitation that are worth knowing before starting using pyQode:

- syntax highlighting is done in the GUI thread. This is a blocking operation. This means that highlighting a new document will block the UI, this is especially problematic when opening big file (10000 lines freeze the UI for about 1s). We've already improved the highlighter performance quite a lot by replacing the use of block user data by bitmask combination (about 5 times faster). But we feel like there is not much things to do to improve the situation. One solution might be to get rid of QSyntaxHighlighter and make highlighting an incremental process (by only highlighing a certain amount of lines before returning to the control to the GUI thread and using a timer to progressively highlight the rest of the file).

- support for multiple cursor will never be as complete as in other editor since multiple cursor cannot be shown by the widget (we can fake multiple selection but not the cursor itself).

#### [[Next: Getting started >>|Getting-started]]