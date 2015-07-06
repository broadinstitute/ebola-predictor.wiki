1) First, install python for android and kivy

http://kivy.org/docs/guide/packaging-android.html#packaging-your-application-into-apk

Build the default distribution with the following command:

```bash

```

Before building the distribution, do the following:
1. Uninstal lapack (otherwise numpy will try to add it)
2. Need the recipe for kivy master. Edit recipes/kivy/recipe.sh like so:
VERSION_kivy=${VERSION_kivy:-master}
3. Install newer Cython:
https://github.com/kivy/python-for-android/issues/306