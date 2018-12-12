## Preconditions:

  You should have Make installed on your system:

    Windows: http://gnuwin32.sourceforge.net/packages/make.htm

    MacOS: Install XCode (it will be included)

    Install Sphinx in your Venv:

    pip install sphinx

    The standard Sphinx build files already exist in sawtooth-next-directory (make.bat, Makefile, conf.py). For more information on installation, go to the Sphinx tutorial docs. 


## Building Locally:

To compile the source reStructuredText files into Html, run command:

make html

or, to build everything into a single document:

make singlehtml

The resulting files will be built into [html, singlehtml] directories accordingly.

For the rest of it, check out the structure in of the existing documentation in the project. In it, you will find examples of hyperlinks, headers, table of contents, etc.

## Publication

Create an account at readthedocs.io or sign-in using your Github account

Associate the Sawtooth NEXT Directory project with your readthedocs account

When a breakage happens in automation (Travis -> readthedocs), test out your fix by pointing the settings in readthedocs at your personal Github branch. Trigger builds manually until the issue is resolved, then submit a PR and point your readthedocs settings back at Sawtooth NEXT main repo.

Sometimes changes don't show up on the hosted page. The latest workaround is to sign into readthedocs.io, go to Projects -> Sawtooth-Next-Directory -> Versions and click "Wipe" (small link to the right of "Save")
