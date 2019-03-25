Next to design tokens, assets can also be extracted for the document. These are extracted using [sketchtool](https://developer.sketchapp.com/guides/sketchtool/) under the hood.

## Marking assets as exportable

All assets that have a slice layer or have been marked as exportable in Sketch will be exported using Hubble.
It is important to note that due to the nature of sketchtool, __all__ assets (sliced or exportable) will be exported with Hubble, thus also those on pages different than your primitives page.

![Mark an asset as exportable](./assets/export-asset.png)