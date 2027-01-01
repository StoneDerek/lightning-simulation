# Lightning simulation

A NetLogo model that grows branching lightning from a cloud to the ground. It's based on the [dielectric breakdown model](https://doi.org/10.1103/PhysRevLett.52.1033) and runs on an irregular triangular mesh.

![Three simulated strikes, each growing from the top of the picture until it touches the terrain](images/strikes.gif)

## Usage

[Run it in a browser](https://stonederek.github.io/simulations/lightning/), or open `lightning.nlogox` in [NetLogo 7](https://ccl.northwestern.edu/netlogo/). Press **setup**, then **run / pause**.

| Setting | Range | Default | What it does |
| --- | --- | --- | --- |
| `eta` | 1 to 6 | 3 | How strongly growth favors steep changes in potential. Higher values branch less. |
| `source-position` | 10 to 90 | 50 | Where the lightning starts, as a percent of the width |
| `grid-spacing` | 3 to 5 | 4 | Mesh size. Smaller is more detailed and slower. |
| `base-height` | 5 to 40 | 20 | Base height of the terrain |
| `terrain-height` | 0 to 44 | 25 | Height of the peaks |
| `peak-count` | 1 to 6 | 3 | Number of peaks |
| `terrain-noise-strength` | 0 to 15 | 7 | Roughness of the terrain |
| `random-seed-value` | 0 to 100000 | 42 | The same seed and settings give the same terrain and strikes |

**step** adds one bond, and **new discharge** starts another strike on the same terrain. The plot shows the height of each strike and the average.

## How it works

1. The cloud and the channel are held at a potential of −1, and the ground at 0.
2. Laplace's equation is solved on the mesh with successive over-relaxation.
3. Each bond next to the channel gets a weight based on how steeply the potential changes along it, raised to the power `eta`. One is picked at random using those weights.
4. Steps 2 and 3 repeat until the channel reaches the terrain.

The Info tab in the model has the full equations and references. There's also a [write-up](https://stonederek.github.io/work/2d-lightning-simulation/) with figures and results.

## Limits

- The model is 2D.
- It leaves out charge inside the cloud, current, and leaders that rise from the ground.
- Growth can only follow the mesh, so the spacing affects the shape of the channel.

## Credits

The original model was made by Derek Stone and Stanley Zhao in 2025. Derek extended it in 2026 with the irregular mesh.
