![pyQode](https://raw.githubusercontent.com/pyQode/pyqode.core/master/doc/source/_static/pyqode-banner.png)

Welcome to the pyQode wiki!

This wiki is the main source of documentation for developers working with (or contributing to) the pyQode project.

This wiki is public, you are encouraged to come and share all kind of personal contributions: new pages, improvements to existing pages, or even simple corrections.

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
