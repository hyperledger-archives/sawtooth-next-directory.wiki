Preconditions:

  You should have Make installed on your system:

    Windows: http://gnuwin32.sourceforge.net/packages/make.htm

    MacOS: Install XCode (it will be included)

Install Sphinx from your Venv:

pip install sphinx

The standard Sphinx build files already exist in sawtooth-next-directory (make.bat, Makefile, conf.py). For more information on installation, go to the Sphinx tutorial docs.

To compile the source reStructuredText files into Html, run command:

make html

or, to build everything into a single document:

make singlehtml

The resulting files will be built into [html, singlehtml] directories accordingly.

For the rest of it, check out the structure in of the existing documentation in the project. In it, you will find examples of hyperlinks, headers, table of contents, etc.