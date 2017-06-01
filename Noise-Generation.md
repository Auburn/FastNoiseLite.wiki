`float GetNoise(float x, float y{, float z})`

Returns the noise type as set by `SetNoiseType()`

## Direct Functions
The following functions ignore the noise type set and just return their corresponding type, all other settings are still used.

`GetWhiteNoiseInt()` can only be used directly along with the 4D implementations of `GetWhiteNoise()` and `GetSimplexNoise()` since they are not accessible through `GetNoise()`.

`GradientPerturb{Fractal}()` must also be used directly since it takes reference floats and changes them directly.

`float GetValue(float x, float y{, float z})`

`float GetValueFractal(float x, float y{, float z})`

`float GetGradient(float x, float y{, float z})`

`float GetGradientFractal(float x, float y{, float z})`

`float GetSimplex(float x, float y{, float z}{, float w})`

`float GetSimplexFractal(float x, float y{, float z})`

`float GetCellular(float x, float y{, float z})`

`float GetCubic(float x, float y{, float z})`

`float GetCubicFractal(float x, float y{, float z})`

`float GetWhiteNoise(float x, float y{, float z}{, float w})`

`float GetWhiteNoiseInt(int x, int y{, int z}{, int w})`

`void GradientPerturb(float& x, float& y{, float& z})`

`void GradientPerturbFractal(float& x, float& y{, float& z})`

## Notes
* All outputs are approximately bounded from -1.0 to 1.0, except for distance functions on cellular noise
* All noise settings are initialised to sensible values so all noise types will function correctly without any setup