# General
`int GetSeed()`

Returns seed

---
`void SetSeed(int seed)`

Default: 1337

Used in all noise generation

---
`void SetFrequency(float frequency)`

Default: 0.01

Used in all noise generation except White Noise

---
`void SetInterp(Interp interp)`

Default: Quintic

Changes the interpolation method used to smooth between noise values

Used in Value and Gradient Noise

Possible interpolation methods (lowest to highest quality):
* Linear
* Hermite
* Quintic

---
`void SetNoiseType(NoiseType noiseType)`

Default: Simplex

Sets the type of noise returned by GetNoise()

Possible noise types:
* Value
* ValueFractal
* Gradient
* GradientFractal
* Simplex
* SimplexFractal
* Cellular
* CellularHQ
* WhiteNoise

# Fractal

`void SetFractalOctaves(unsigned int octaves)`

Default: 3

Used in all fractal noise generation

---
`void SetFractalLacunarity(float lacunarity)`

Default: 2.0

Used in all fractal noise generation

---
`void SetFractalGain(float gain)`

Default: 0.5

Used in all fractal noise generation

---
`void SetFractalType(FractalType fractalType)`

Default: FBM

Used in all fractal noise generation

Possible fractal types:
* FBM
* Billow
* RigidMulti

# Cellular

`void SetCellularDistanceFunction(CellularDistanceFunction cellularDistanceFunction)`

Default: Euclidean

The distance function used to calculate the cell for a given point

Possible distance functions:
* Euclidean
* Manhattan
* Natural

(Natural is a blend of Euclidean and Manhattan to give curved cell boundaries)

---
`void SetCellularReturnType(CellularReturnType cellularReturnType)`

Default: Cell Value

What value does the function return from its calculations

Possible return types:
* CellValue
* NoiseLookup
* Distance2Center
* Distance2CenterXValue
* Distance2CenterSq
* Distance2CenterSqXValue
* Distance2Edge
* Distance2EdgeXValue
* Distance2EdgeSq
* Distance2EdgeSqXValue

Distance2 functions return distance from given point to the center/edge of its cell, they are always positive and unbounded

XValue means the output will be multiplied by the cell value

NoiseLookup requires another FastNoise object be set with SetCellularNoiseLookup() to function

---
`void SetCellularNoiseLookup(FastNoise* noise)`

Noise used to calculate a cell value if cellular return type is NoiseLookup

The lookup value is acquired through GetNoise() so ensure you SetNoiseType() on the noise lookup, value, gradient or simplex is recommended

# Position Warping

`void SetPositionWarpAmp(float positionWarpAmp)`

Default: 1.0

Sets the maximum warp distance from original location when using PositionWarp{Fractal}(...)