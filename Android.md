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

2) Build app for android

```bash
./buildapp.py --dir evdcare --build release 
```
The directory containing the app files is specified with the argument --dir, while the build options with --build. 

The build options are either release or debug. The app can be installed directly if build in debug mode, by using the following argument "debug installd" (don't forget the quotation marks). 

