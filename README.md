# Khronos avatar extensions demo

This static demo loads the Khronos testbed sample model with Babylon.js's experimental support for the [Khronos avatar extensions proposal](https://github.com/KhronosGroup/glTF/pull/2512). Try **Look up**, then **Blink + look up**, to see the model suppress eye rotation during the blink. You can also switch to an authored camera view or apply a reference pose.

## Credits and licenses

- `sample-model.glb` is a character model by Squarebit Studios, adapted by the Khronos character testbed. The model is unchanged in this demo and is licensed under [Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The pinned [testbed attribution](https://github.com/Kjakubzak/khr_character_testbed/blob/681cd2f09b5bb3db432b5fad1ff060f24d6abe4a/Assets/SampleAssets/ATTRIBUTION.md) describes the source and adaptations.
- `demo.js` bundles the experimental Babylon.js loader and demo code. The Babylon.js portions and `photoStudio.env` from `@babylonjs/viewer` 9.40.0 are distributed under the Apache License, Version 2.0. See the [license](LICENSES/Apache-2.0.txt) and [Babylon.js notice](LICENSES/Babylon.js-NOTICE.txt).

Licenses apply to the files listed above. No single license is intended to cover every file in this repository.
