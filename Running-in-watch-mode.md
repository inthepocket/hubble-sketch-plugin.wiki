The easiest way to develop against the plugin codebase is to start it in watch mode. You can then symlink the plugin built by skpm to your Sketch plugin directory and it will be available in Sketch itself, refreshing code at runtime.


__Build the plugin once first, so we can symlink:__

```console
$ npm run build
$ ln -s /location/of/repo/on/disk/hubble-sketch-plugin.sketchplugin "$HOME/Library/Application Support/com.bohemiancoding.sketch3/Plugins"
```

__Start watch mode:__

```console
$ npm run watch
```