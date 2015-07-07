1) First, install python for android and kivy

http://kivy.org/docs/guide/packaging-android.html#packaging-your-application-into-apk

Build the default distribution with the following command:

```bash
./distribute.sh -m "openssl pil kivy numpy"
```

Before building the distribution, do the following:
1. Uninstal lapack (otherwise numpy will try to add it)
2. Need the recipe for kivy master. Edit recipes/kivy/recipe.sh like so:
VERSION_kivy=${VERSION_kivy:-master}
3. Install newer Cython:
https://github.com/kivy/python-for-android/issues/306
4. No need to set the P4A_kivy_DIR environment variable if the python-for-android and kivy repos are inside the same parent folder

2) Extract the models to package in the app

```bash
extract.py [-h] [-d DIR] [-m MODELS] [-p PRED]
```
* -h, --help            show this help message and exit
* -d DIR, --dir DIR     App directory
* -m MODELS, --models MODELS
                        List of folders storing the ranked models
* -p PRED, --pred PRED  Predictor to use

```bash
./extract.py --dir ebolacare --models ../models --pred nnet
```

The models folder needs to contain a file named ranking.txt resulting from running rank_models.py.

3) Build app for android

```bash
./build.py --dir evdcare --build release 
```
The directory containing the app files is specified with the argument --dir, while the build options with --build. 

The build options are either release or debug. The app can be installed directly if build in debug mode, by using the following argument "debug installd" (don't forget the quotation marks). 

4) Sign Android app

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



