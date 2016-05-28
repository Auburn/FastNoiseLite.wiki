# Usage
Copy FastNoise.h and FastNoise.cpp into your project

`#include "FastNoise.h"`

## Getting Started
Using FastNoise to create a 2D heightmap

    FastNoise myNoise; // Create a FastNoise object
    myNoise.SetNoiseType(FastNoise::SimplexFractal); // Set the desired noise type

    float heightMap[32][32]; // 2D heightmap to create terrain

    for (int x = 0; x < 32; x++)
    {
        for (int y = 0; y < 32; y++)
        {
            heightMap[x][y] = myNoise.GetNoise(x,y);
        }
    }

## Documentation
[Noise Settings](https://github.com/Auburns/FastNoise/wiki/Noise-Settings)

[Noise Generation](https://github.com/Auburns/FastNoise/wiki/Noise-Generation)