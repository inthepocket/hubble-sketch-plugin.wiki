> If you encounter an issue which is not listed here, take a look at [the issues](https://github.com/inthepocket/hubble-sketch-plugin/issues) or [create a new one](https://github.com/inthepocket/hubble-sketch-plugin/issues/new).

## Hubble.app does not open when exporting

Try opening the Hubble.app first and then exporting again.

If you haven't opened the Hubble.app before, the Sketch plugin won't be able to launch the application due to Gatekeeper restrictions on macOS.

## I have to reconfigure my project name every time

We have found that for designers using [Abstract](https://www.abstract.com/) the configured project name resets every time. This identifier is stored in the Sketch file, and it is possible that Abstract (or other tools) perform additional processing on your Sketch file which might impact the metadata stored in the Sketch file.

If this happens, configure your project name via an artboard instead.
