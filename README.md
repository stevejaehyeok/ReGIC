# ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction

⭐ If you find ReGIC interesting, please consider starring this repository. Thank you!

> [Jaehyeok Kim](https://stevejaehyeok.github.io/) · [Dan Xu](https://www.danxurgb.net/)<sup>\*</sup>  
>
> The Hong Kong University of Science and Technology (HKUST)  
> <sup>\*</sup>Corresponding author

**[🌐 Project Page](https://stevejaehyeok.github.io/ReGIC_page/) · [📄 Paper](https://arxiv.org/abs/2612.07983) · [🤗 Hugging Face](https://huggingface.co/papers/2612.07983)**
<!-- Add Hugging Face URLs when available. -->

[![ReGIC reconstructs the bench and Library scenes from single images and preserves their object arrangements under simulation. The right panel shows interactive editing in Library.](assets/teaser.webp)](https://stevejaehyeok.github.io/ReGIC_page/)

ReGIC reconstructs physically stable, editable 3D scenes from a single image. It completes occluded objects and their supporting geometry by coupling image layers and passing geometry guidance between the scene and its objects. The framework uses pretrained models without additional training.

## 🚩 Updates

- The code has not yet been released. Please stay tuned for updates.

## Framework

- **Token Routing for Image-Layer Coupling (TRIC)** shares tokens across corresponding regions of the input and inpainted layers to keep their geometry consistent.
- **Homography-based Rectification (HomoRect)** aligns each object crop with the object generator's camera. Adaptive framing fits the observed geometry inside the generation volume.
- **Reciprocal Geometry Guidance (RGG)** uses object-relative depth to refine the scene geometry, then uses the refined geometry to guide object regeneration in context.

![ReGIC framework. TRIC couples the image layers, HomoRect rectifies object crops, and RGG exchanges geometry guidance between the scene and its objects.](assets/framework.webp)

## Results

On **80 3D-FRONT scenes**, ReGIC achieves the following mean scores.

| Source-view IoU ↑ | Stability after 1 s ↑ | Object drift ↓ |
| ---: | ---: | ---: |
| 97.31% | 84.48% | 3.64 cm |

The comparison shows reconstructions at initialization (**Step 0**) and after one second of simulation (**Step 60**) on SPIn-NeRF and the Custom Dataset.

[![Step 0 and Step 60 physics comparisons across seven methods for five scenes, with ReGIC in the rightmost column.](assets/physics-comparison.webp)](https://stevejaehyeok.github.io/ReGIC_page/#physics)

[Object-level editing demos](https://stevejaehyeok.github.io/ReGIC_page/#editing) · [Interactive physics replays](https://stevejaehyeok.github.io/ReGIC_page/#physics)

## BibTeX

~~~bibtex
@article{kim2026regic,
  title   = {{ReGIC}: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction},
  author  = {Kim, Jaehyeok and Xu, Dan},
  journal = {arXiv preprint arXiv:2612.07983},
  year    = {2026},
}
~~~

## 📜 Sincere Acknowledgement

We sincerely thank the teams behind [MoGe-3](https://github.com/microsoft/MoGe) and [Pixal3D](https://ldyang694.github.io/projects/pixal3d/) for sharing their models. ReGIC uses MoGe-3 for monocular scene geometry estimation and Pixal3D for pixel-aligned 3D object generation.
