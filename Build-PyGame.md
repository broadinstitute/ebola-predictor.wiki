Adapted from the Snow Leopard installation steps described [here](http://smash.psych.nyu.edu/labwiki/PyGameSetup)

1. Install libpng, xorg-libXext, and xorg-libXrandr using MacPorts.

2. Download the 1.2 dmg files for [SDL](http://www.libsdl.org/download-1.2.php), [SDL_image](http://www.libsdl.org/projects/SDL_image/release-1.2.html), [SDL_mixer](http://www.libsdl.org/projects/SDL_mixer/release-1.2.html), and [SDL_ttf](http://www.libsdl.org/projects/SDL_ttf/release-1.2.html).

3. Drag the framework folders into /Library/Frameworks

4. Edit the SDL_image.h, SDL_mixer.h, and SDL_ttf.h files so that the SDL imports don't have the SDL folder in the path, for example: #include <SDL.h> instead of #include </SDLSDL.h>

5. Download the source of PyGame 1.9:
```bash
curl -O 'http://www.pygame.org/ftp/pygame-1.9.1release.tar.gz'
```

6. Export some flags needed for the build process:

```bash
export CC='/usr/bin/gcc' CFLAGS='-isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk -I/opt/local/include/ -arch x86_64'
export LDFLAGS='-arch x86_64'
export ARCHFLAGS='-arch x86_64'
```

7. Untar PyGame source and change into its folder:

```bash
tar xf pygame-1.9.1release.tar.gz
cd pygame-1.9.1release
```

8. Edit the src/scale_mmx64.c file and replace all occurrences of movsxl by movslq. Essentially, [this patch](https://trac.macports.org/browser/trunk/dports/python/py-game/files/patch-src_scale_mmx64.c.diff).

9. Config, build, and install:

```bash
python setup.py config
python setup.py build
python setup.py install
```
