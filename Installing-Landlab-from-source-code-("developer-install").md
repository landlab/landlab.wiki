If you intend to modify the Landlab code base, including design of new components, you will probably want to install Landlab directly from the code. This way, when you modify the code, the changes you have made will be reflected immediately in your Landlab library. This section provides information on how to do this.

The process breaks down to three parts:

1. Fork our code repository on [Github](http://github.com) to give you a copy of the code on your own machine.
2. Install the Landlab library from the code; updating the code will automatically update your install.
3. Periodically, update your local Landlab code from Github to keep up to date with bug fixes, updates etc.

__Note__

For dev work, we actively recommend Anaconda over the Enthought Python Distribution, especially on Windows machines. This is because it ships with a working compiler already associated with Python, whereas the EPD does not. On a Mac, this is less important as the Xcode app (available through iTunes) gives you the necessary compilers instead - install it now if you don’t have it! If you choose to use the EPD on a Windows machine, however, you’ll need to install separately either Visual Basic or MinGW and successfully associate them with your Python install. Email the development team if you're really struggling. But unless you’re really invested in Canopy and the EPD, uninstalling it and replacing with Anaconda is probably the more stress-free way to go.
Either way, you’ll need a working C++ compiler running alongside Python to be able to perform a full developer install. You’ll see errors referring to [Cython](http://landlab.readthedocs.org/en/latest/coding_style.html#cython) if you don’t have working compiler when calling python setup.py develop.

# 1. Getting the code from Github

Landlab development takes place in your own _fork_ of the main Landlab repository. A fork is a mirror of the repository and is hosted on your personal GitHub account. You will use this fork for developing new Landlab features. Your changes will migrate to the core repository (for review and merging) by requesting that the main repository “pull” in your changes. This is known as a pull request and is facilitated through the GitHub website.