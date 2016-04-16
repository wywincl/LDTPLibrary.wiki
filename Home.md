# LDTPLibrary User Guide
Usage
-------
    *** Settings ***
    Library    LDTPLibrary
    
    *** Test Cases ***
    TestDemo
        Launch APP    gedit
        Close Window    *-gedit

Topics
------
  
- `Keyword documentation`_
- `README file`_ (overview of the project)
- `INSTALL readme file`_ (installation instructions, how to get started)
- `BUILD readme file`_ (notes for developers)
- [[Features Under Development|Features Under Development]] (proposals of new features)  

.. _README: /wywincl/robotframework-ldtplibrary/blob/master/README.rst
.. _Keyword documentation: http://robotframework.org/LDTPLibrary/doc/Selenium2Library.html
.. _README file: README_
.. _INSTALL readme file: /wywincl/robotframework-ldtplibrary/blob/master/INSTALL.rst
.. _BUILD readme file: /wywincl/robotframework-ldtplibrary/blob/master/BUILD.rs