<div align="center">

<h1>PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars</h1>

<p>
  Zhaoxin Shi<sup>1</sup>,
  Shutong Zhou<sup>1</sup>,
  Zhongyi Zhang<sup>1</sup>,
  Yanpu Yu<sup>1</sup>,
  Tianyi Wei<sup>2*</sup>,
  Weiming Zhang<sup>1*</sup>
</p>

<p>
  <sup>1</sup>Anhui Provincial Key Laboratory of Digital Security, University of Science and Technology of China (USTC)<br>
  <sup>2</sup>Microsoft<br>
  <sup>*</sup>Corresponding Authors
</p>

<p>
  <img src="https://img.shields.io/badge/Conference-AAAI%202027-blue.svg" alt="AAAI 2027">
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-orange.svg" alt="Code Coming Soon">
  <a href="assets/Demo720P.mp4"><img src="https://img.shields.io/badge/Demo-Video%20(720P)-green.svg" alt="Demo Video"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/BibTeX-Cite-lightgrey.svg" alt="BibTeX"></a>
</p>

</div>

---

> [!IMPORTANT]
> **🚧 Code is Coming Soon!**
> We are currently cleaning and organizing the codebase. Stay tuned!

---

## Teaser

<p align="center">
  <img src="assets/teaser.png" width="100%" alt="PUG Expressive 3D Gaussian Human Avatars">
</p>

**Expressive 3D Gaussian human avatars reconstructed by PUG.** Our method supports diverse subjects, clothing styles, body motions, and cross-pose driving while preserving subject-specific appearance and articulated details.

---

## News & Release Roadmap

- **[2026.12]** Initialized the official repository with paper visuals and demo video.
- **Release Checklist**:
  - [x] Project visuals and 720P demo video
  - [ ] Full training & novel-view / cross-pose inference code (*in progress*)
  - [ ] MHR / SMPL-X preprocessing & hierarchical LBS volume scripts (*in progress*)
  - [ ] Extended version paper link (arXiv)

---

## Demo Video

- 🎬 **[Watch / Download 720P Demo Video](assets/Demo720P.mp4)**

---

## Monocular Video-Driven Animation

<p align="center">
  <img src="assets/mono.png" width="90%" alt="Monocular Video-Driven Animation">
</p>

Driven by skeleton states extracted from monocular videos (e.g., via SAM 3D BODY), PUG generalizes to unseen poses while preserving coherent body articulation, hand gestures, and subject-specific appearance.

---

## Citation

If you find this work helpful for your research, please consider citing:

```bibtex
@inproceedings{shi2027pug,
  title     = {PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars},
  author    = {Shi, Zhaoxin and Zhou, Shutong and Zhang, Zhongyi and Yu, Yanpu and Wei, Tianyi and Zhang, Weiming},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```
