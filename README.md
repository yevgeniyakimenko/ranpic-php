# RanPic (PHP)

Pick a hue and get a random, kaleidoscope-like avatar. This version draws the image on the server with PHP and the GD library.

There's also a [browser version](https://github.com/yevgeniyakimenko/ranpic), built with Vue, that you can [try online](https://ranpic.netlify.app/).

## How it works

1. `makeImage.php` draws 8–12 random ellipses and polygons in shades of the chosen hue, on a transparent background.
2. It crops the middle of the drawing and mirrors it horizontally and vertically.
3. The four mirrored parts are joined into one symmetrical image.

## Run it

You need PHP with the GD extension. From the project folder:

```bash
php -S localhost:8000
```

Then open <http://localhost:8000>.
