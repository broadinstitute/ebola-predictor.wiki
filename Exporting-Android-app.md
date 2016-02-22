###Preparation

These instructions assume you are on Linux (tested on Ubuntu 12.04) when building Android apps.
Start by installing [kivy](http://kivy.org) and [python for android](https://github.com/kivy/python-for-android), as detailed in [this guide](http://kivy.org/docs/guide/packaging-android.html#packaging-your-application-into-apk).

Before building the python-for-android distribution, do the following:

1. Uninstall the lapack package (otherwise numpy will try to add it)
2. Need the recipe for kivy master. Edit recipes/kivy/recipe.sh like so:

```text
VERSION_kivy=${VERSION_kivy:-master}
```

3. Install newer Cython: https://github.com/kivy/python-for-android/issues/306

4. No need to set the P4A_kivy_DIR environment variable if the python-for-android and kivy repos are inside the same parent folder

Now you can build the default distribution with the following command:

```bash
./distribute.sh -m "openssl pil kivy numpy"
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

###Build apps

The build.py script does all the steps for you:

```bash
build.py [-h] [-d DIR] [-b BUILD]
```

* -d, --dir: Directory containing the app source code and other resources
* -b, --build: Build options, need to be enclosed in quotation marks if they more than one

####Building Android apps

```bash
./build.py --dir ebolacare --build release 
```

The directory containing the app files is specified with the argument --dir, while the build options with --build. 

The build options are either release or debug. The app can be installed directly if build in debug mode, by using the following argument "debug installd" (don't forget the quotation marks). 

The build script reads the settings.cfg file looking for a line starting with python-for-android=... and pointing to the folder where python-for-android was installed.

####Signing Android apps

First of all, create the keystore:

```bash
keytool -genkey -v -keystore ./ebolacare.keystore -alias ebolacare -keyalg RSA -keysize 2048 -validity 10000
```

and enter passwords for the store and the key (they can be the same). This step is required only once.

Then sign the package:

```bash
jarsigner -verbose -keystore ebolacare.keystore -storepass <PASSWORD> -keypass <PASSWORD> EbolaCARE-<VERSION>-release-unsigned.apk ebolacare
```

and finally align the package to produce the one ready to upload to the Google Play store:

```bash
zipalign -v 4 EbolaCARE-<VERSION>-release-unsigned.apk EbolaCARE-<VERSION>-release-ready.apk
```