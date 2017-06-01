# General
`int GetSeed()`

Returns seed

***
`void SetSeed(int seed)`

Default: 1337 

Using different seeds will cause the noise output to change

Used in all noise generation

***
`void SetFrequency(float frequency)`

Default: 0.01

Affects how coarse the noise output is

Used in all noise generation except White Noise

***
`void SetInterp(Interp interp)`

Default: Quintic

Changes the interpolation method used to smooth between noise values

Used in Value and Perlin Noise

Possible interpolation methods (lowest to highest quality):
* Linear
* Hermite
* Quintic

***
`void SetNoiseType(NoiseType noiseType)`

Default: Simplex

Sets the type of noise returned by `GetNoise()`

Possible noise types:
* Value
* ValueFractal
* Perlin
* PerlinFractal
* Simplex
* SimplexFractal
* Cellular
* WhiteNoise
* Cubic
* CubicFractal

***
# Fractal

`void SetFractalOctaves(int octaves)`

Default: 3 

The amount of noise layers used to create the fractal

Used in all fractal noise generation

***
`void SetFractalLacunarity(float lacunarity)`

Default: 2.0 

The frequency multiplier between each octave

Used in all fractal noise generation

***
`void SetFractalGain(float gain)`

Default: 0.5 

The relative strength of noise from each layer when compared to the last

Used in all fractal noise generation

***
`void SetFractalType(FractalType fractalType)`

Default: FBM

Used in all fractal noise generation

Possible fractal types:
* FBM
* Billow
* RigidMulti

***
# Cellular
`void SetCellularDistanceFunction(CellularDistanceFunction cellularDistanceFunction)`

Default: Euclidean

The distance function used to calculate the cell for a given point

Possible distance functions:
* Euclidean
* Manhattan
* Natural

Natural is a blend of Euclidean and Manhattan to give curved cell boundaries

***
`void SetCellularReturnType(CellularReturnType cellularReturnType)`

Default: Cell Value

What value does the cellular function return from its calculations

Possible return types:
* CellValue 
* NoiseLookup
* Distance
* Distance2
* Distance2Add
* Distance2Sub
* Distance2Mul
* Distance2Div

Only CellValue is bounded between -1.0 and 1.0, all distance return types have a minimum of 0 and varying maximums

NoiseLookup requires another FastNoise object be set with `SetCellularNoiseLookup()` to function

***
`void SetCellularNoiseLookup(FastNoise* noise)`

Noise used to calculate a cell value if cellular return type is NoiseLookup

The lookup value is acquired through `GetNoise()` so ensure you `SetNoiseType()` on the noise lookup, value, perlin or simplex is recommended

***
`void SetCellularDistance2Indicies(int cellularDistanceIndex0, int cellularDistanceIndex1)`

Default: 0, 1

Sets the 2 distance indicies used for distance2 return types

Note: index0 should be lower than index1

Both indicies must be >= 0, index1 must be < 4
	
***
`void SetCellularJitter(float cellularJitter)`

Default: 0.45

Sets the maximum distance a cellular point can move from its grid position

Note: Setting this high will make cellular grid artifacts more common 

***
# Gradient Perturb

`void SetGradientPerturbAmp(float gradientPerturbAmp)`

Default: 1.0

Sets the maximum perturb distance from original location when using `GradientPerturb{Fractal}()`

