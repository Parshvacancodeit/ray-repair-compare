# Ray Repair: see the difference

Drag across real Unreal Engine frames to compare one light sample per pixel with what our neural network rebuilds from it.

**[Open the comparison](https://parshvacancodeit.github.io/ray-repair-compare/)** · [Read the case study](https://parshvacancodeit.github.io/work/ray-repair.html)

[![A door rendered with one sample per pixel](img/door_noisy.jpg)](https://parshvacancodeit.github.io/ray-repair-compare/)

At one sample per pixel, most of the image is black. The network has to work out the missing light from that noisy frame, the engine's guide images, and what it remembers from earlier frames.

| Result | Measured on |
|---|---|
| About 17 ms added per frame, live in Unreal Engine 5 | RTX 3060 Ti |
| 8 of 9 test sequences better than SVGF, +0.83 dB PSNR on average | NoiseBase Test8 |
| Memory between frames cut from 510 MB to 57 MB | Final model |
| Red kept in the output raised from 0.71 to 0.98, with no retraining | Unreal frames |

## What still fails

- Very dark interiors can show soft smudges, because almost no pixel catches light.
- Sharp shadows and mirror reflections come out softer than a fully converged render.
- A faint halo can appear where buildings meet a bright sky.

## About the project

Ray Repair was built by a six-person team at USC in Fall 2026. I worked on the model, training, evaluation and ONNX export. This repo holds the comparison page, not the training code.

[Parshva Patel](https://parshvacancodeit.github.io)
