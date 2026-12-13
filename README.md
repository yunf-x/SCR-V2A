<div align="center">

# Semantic-Critical Regions for Video-to-Audio Generation

Yun Fang, Wei Guo, Zhuonan Liang, Heng Wang, Weidong Cai  
*The University of Sydney · ACM Multimedia Asia 2026*

[![arXiv](https://img.shields.io/badge/arXiv-2610.23021-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2610.23021)
<!--![Conference Paper](https://img.shields.io/badge/Conference_Paper-Coming_Soon-lightgrey?style=flat-square)
![Project Page](https://img.shields.io/badge/Project_Page-Coming_Soon-lightgrey?style=flat-square)-->

</div>

## 📰 News

- **[2026.10]** 🔥 Our paper is now available on [arXiv](https://arxiv.org/abs/2610.23021)!
- **[2026.10]** 🎉 We are excited to announce that SCR-V2A has been accepted to **ACM Multimedia Asia 2026**!

## 📝 Abstract

In real-world videos, sound events are often associated with localized and fine-grained visual cues, such as object motion, object-part dynamics, contact events, and interactions between objects. Existing video-to-audio (V2A) methods employ implicit conditioning based on global visual representations or explicit control derived from temporal and spatial cues. However, subtle sound-producing and sound-indicative interactions remain insufficiently captured, leaving room for more precise visual conditioning of sound-event semantics and temporal dynamics. Motivated by this observation, we refer to regions containing such sound-relevant visual evidence as **Semantic-Critical Regions (SCRs)** and introduce **SCR-V2A**, a V2A generation framework that explicitly localizes and encodes SCRs as fine-grained visual guidance for audio generation. Specifically, we first identify SCRs through sound-related visual localization. We then transform the localized regions into a control representation through adapter-based dual visual encoding, which jointly captures global visual context and fine-grained sound-relevant evidence. The representation is used to condition a downstream audio generation model. Experiments on both in-domain and out-ofdomain benchmarks demonstrate that SCR-V2A achieves strong performance in distribution matching and audio quality while remaining competitive in cross-modal alignment and requiring few trainable parameters. These results highlight the value of prioritizing fine-grained, sound-relevant visual regions for V2A generation.

## 🚀 Features

- **Fine-Grained Visual Conditioning:** Focuses on acoustically informative regions beyond coarse object-level representations.
- **Sound Source Awareness:** Highlights local visual interactions associated with sound production.
- **Temporal Sound Event Composition:** Adapts generated audio to changing visual events, including concatenated video sequences.
- **Cross-Domain Generalization:** Demonstrates strong performance on both VGGSound and CountixAV.
- **Parameter Efficiency:** Leverages pretrained backbones and adapter-based conditioning to reduce trainable parameters.

## ✨ Method Overview

<p align="center">
  <img src="assets/method.png" width="95%" alt="SCR-V2A Framework">
</p>

SCR-V2A consists of three main components:

1. **Sound-Related Visual Localization:** Identifies SCRs using sound-event predictions and class activation maps, without requiring spatial annotations.
2. **Adapter-Based Dual Visual Encoding:** Combines contextual video features with SCR-guided representations.
3. **Control-Guided Audio Generation:** Incorporates the combined visual features and predicted semantic tags into an audio latent diffusion model.

## 🙏 Acknowledgements

A huge thank you to the authors and contributors of the following amazing works! We deeply appreciate their inspiring research and generous contributions to the open-source community:

- [SynchFormer](https://github.com/v-iashin/Synchformer)
- [AudioLDM](https://github.com/haoheliu/AudioLDM)
- [Grad-CAM](https://arxiv.org/abs/1610.02391)
- [ControlNet](https://github.com/lllyasviel/ControlNet)

## 📖 Citation

If you find our work useful, please consider citing:

```bibtex
@misc{fang2026scrv2a,
    title={Semantic-Critical Regions for Video-to-Audio Generation},
    author={Yun Fang and Wei Guo and Zhuonan Liang and Heng Wang and Weidong Cai},
    year={2026},
    eprint={2610.23021},
    archivePrefix={arXiv},
    url={https://arxiv.org/abs/2610.23021}
}
```

## 📬 Contact

If you have any questions, feedback, or are interested in research collaborations, please feel free to reach out to [Yun Fang](mailto:yun.fang@sydney.edu.au).
