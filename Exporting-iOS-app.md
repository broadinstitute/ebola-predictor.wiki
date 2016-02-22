###Preparation

These instructions assume you are on Mac OSX (tested on 10.9.5) when building iOS apps.
Start by installing [kivy-ios](https://github.com/kivy/kivy-ios), as detailed in [this guide](http://kivy.org/docs/guide/packaging-ios.html).

The guide mentions the installation of several dependencies (autoconf, automake, libtool, pkg-config) using [brew](http://brew.sh/), note that [MacPorts](https://www.macports.org/) can be used as well.

Build the kivy and numpy recipes using the toolchain script inside the kivy-ios distribution:

```bash
./toolchain.py build kivy
```

```bash
./toolchain.py build numpy
```

###Package models 

Extract the models to package in the app using the extract.py script:

```bash
extract.py [-h] [-d DIR] [-m MODELS] [-p PRED]
```

* -d, --dir: App directory
* -m, --models: List of folders storing the ranked models
* -p, --pred: Predictor to use

For example:

```bash
./extract.py --dir ebolacare --models ../models --pred nnet
```

Note that the models folder needs to contain a file named ranking.txt resulting from running rank_models.py. Also, only the nnet or lreg predictors can be used, since the ones based on scikit-learn need the fortran compiler to work for android, and this is [quite difficult](http://stackoverflow.com/questions/22544990/compiling-scipy-to-android-has-it-been-done-any-help-on-how-to-compile-the-fo) to get to work properly.

###Testing apps

The apps can be tested as a native application on the desktop by using the run.py script, and simply passing the folder containing the app files:

```bash
run.py --dir ebolacare
```

Testing the app on Mac OSX requires [PyGame](http://www.pygame.org/), which is not easy to install if one is not using the system Python. Installation steps that worked with [Anaconda Python](https://store.continuum.io/cshop/anaconda/) on Mac OSX 10.9.5 are available [here](Build-PyGame).

###Build apps

The build.py script does all the steps for you:

```bash
build.py [-h] [-d DIR] [-b BUILD]
```

* -d, --dir: Directory containing the app source code and other resources
* -b, --build: Currently ignored when building for iOS

The settings.cfg file must contain a line starting with kivy-ios=... and pointing to the folder where kivy-ios was installed. If the build script runs successfully, it will generate an XCode project inside the kivy-ios folder, which can then be opened to build the app for iOS.