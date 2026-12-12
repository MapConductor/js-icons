# @mapconductor/js-icons

Framework-independent marker icons and region-neutral glyphs for MapConductor:
`PinGlyphIcon`, `TeardropPinIcon`, `RoundedSquarePinIcon`, `ThumbnailPinIcon`,
`PhotoCardPinIcon`, `CircleIcon`, `FlagIcon`, `RoundInfoBubbleIcon`,
`RightTailInfoBubbleIcon` and `CommonMapIcons`. They only build `BitmapIcon`s
from `@mapconductor/js-sdk-core`, so there is no UI binding: Vue apps import this
package directly (there is no `vue-icons`), and `react-icons` re-exports it.

Moved out of react-icons without changes (`src/` and `test/` are byte-identical).

```ts
import { CommonMapIcons, PinGlyphIcon } from '@mapconductor/js-icons';

const hospital = new PinGlyphIcon(CommonMapIcons.hospital, {
  fillColor: '#e53935',
  glyphColor: '#ffffff',
});
```

Regional packs: `@mapconductor/js-icons-jp`, `js-icons-us`, `js-icons-weather`.

```shell
npm run build
npm test        # builds, then node:test
```
