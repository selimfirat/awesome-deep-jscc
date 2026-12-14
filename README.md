<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome DeepJSCC" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-DeepJSCC-0F766E?style=flat-square&labelColor=111827" alt="Awesome DeepJSCC"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-19-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-17-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-deep-jscc/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-deep-jscc/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **DeepJSCC**.

## Contents

- [Papers](#papers)
  - [Foundational DeepJSCC & Adaptive Architectures](#foundational-deepjscc-adaptive-architectures) (7)
  - [Generative & Diffusion-Based JSCC](#generative-diffusion-based-jscc) (4)
  - [Distributed, Multi-User & NOMA JSCC](#distributed-multi-user-noma-jscc) (3)
  - [Nonlinear Transform & Digital-Modulation JSCC](#nonlinear-transform-digital-modulation-jscc) (5)
- [Open-Source Repositories](#open-source-repositories) (17)
  - [Paper Implementations](#paper-implementations)
  - [Simulation Toolkits & Frameworks](#simulation-toolkits-frameworks)
- [Datasets & Benchmarks](#datasets--benchmarks) (3)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [FAQ](#faq)
- [Related Lists](#related-lists)
- [Data Files & AI Agents](#data-files--ai-agents)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Foundational DeepJSCC & Adaptive Architectures

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Deep Joint Source-Channel Coding for Wireless Image Transmission**](https://doi.org/10.1109/tccn.2019.2919300) | IEEE TCCN | Introduces convolutional DeepJSCC mapping pixels directly to complex channel symbols without separate compression or channel codes. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tccn.2019.2919300) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1809.01733) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1809.01733) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/vale817/DeepJSCC) | <a><img src="https://img.shields.io/badge/2019-111827?style=flat-square" alt="2019"></a> | <a><img src="https://img.shields.io/badge/2k-0F766E?style=flat-square" alt="2k"></a> |
| [**DeepJSCC- f: Deep Joint Source-Channel Coding of Images With Feedback**](https://doi.org/10.1109/jsait.2020.2987203) | IEEE JSAIT | Uses noisy or noiseless channel output feedback across layered transmissions to refine wireless image reconstruction. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsait.2020.2987203) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1911.11174) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1911.11174) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/deepJSCC-feedback) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/612-0F766E?style=flat-square" alt="612"></a> |
| [**Deep Learning for Joint Source-Channel Coding of Text**](https://doi.org/10.1109/icassp.2018.8461983) | IEEE ICASSP | Applies sequence-to-sequence neural encoders and decoders to preserve sentence semantics over erasure and noisy channels. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/icassp.2018.8461983) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1802.06832) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1802.06832) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/hypnopump/jscc_tensorflow) | <a><img src="https://img.shields.io/badge/2018-111827?style=flat-square" alt="2018"></a> | <a><img src="https://img.shields.io/badge/553-0F766E?style=flat-square" alt="553"></a> |
| [**SwinJSCC: Taming Swin Transformer for Deep Joint Source-Channel Coding**](https://doi.org/10.1109/tccn.2024.3424842) | IEEE TCCN | Adapts Swin Transformer backbones with SNR- and rate-modulation modules for single-model variable-rate DeepJSCC. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tccn.2024.3424842) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2308.09361) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2308.09361) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/semcomm/SwinJSCC) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/358-0F766E?style=flat-square" alt="358"></a> |
| [**WITT: A Wireless Image Transmission Transformer for Semantic Communications**](https://doi.org/10.1109/icassp49357.2023.10094735) | IEEE ICASSP | Uses hierarchical Swin Transformer blocks with spatial channel modulation for SNR-adaptive wireless image transmission. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/icassp49357.2023.10094735) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2211.00937) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2211.00937) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/KeYang8/WITT) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/294-0F766E?style=flat-square" alt="294"></a> |
| [**Deep Joint Source-Channel Coding for Adaptive Image Transmission Over MIMO Channels**](https://doi.org/10.1109/twc.2024.3422794) | IEEE TWC | Adapts vision-transformer DeepJSCC encoders and decoders to arbitrary MIMO channel matrices via spatial multiplexing and SVD precoding. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2024.3422794) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2309.00470) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2309.00470) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/aprilbian/ST_JSCC) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/161-0F766E?style=flat-square" alt="161"></a> |
| [**Joint Source–Channel Coding: Fundamentals and Recent Progress in Practical Designs**](https://doi.org/10.1109/jproc.2024.3477331) | Proceedings of the IEEE | Reviews information-theoretic foundations and neural architectures for practical deep joint source-channel coding across modalities. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jproc.2024.3477331) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2409.17557) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2409.17557) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/135-0F766E?style=flat-square" alt="135"></a> |

### Generative & Diffusion-Based JSCC

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Generative Joint Source-Channel Coding for Semantic Image Transmission**](https://doi.org/10.1109/jsac.2023.3288243) | IEEE JSAC | Uses pretrained generative models at the receiver to improve perceptual fidelity of JSCC reconstructions under severe noise. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2023.3288243) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2211.13772) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2211.13772) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/pyInvenio/generativejscc) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/268-0F766E?style=flat-square" alt="268"></a> |
| [**CDDM: Channel Denoising Diffusion Models for Wireless Semantic Communications**](https://doi.org/10.1109/twc.2024.3379244) | IEEE TWC | Inserts a channel-noise-aware denoising diffusion module after Rayleigh and AWGN equalization to clean received JSCC latent representations. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2024.3379244) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2309.08895) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2309.08895) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/computationelewetenschapsgroep/genai-telecom) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/236-0F766E?style=flat-square" alt="236"></a> |
| [**High Perceptual Quality Wireless Image Delivery with Denoising Diffusion Models**](https://doi.org/10.1109/infocomwkshps61880.2024.10620904) | IEEE INFOCOM WKSHPS | Combines DeepJSCC with a receiver-side denoising diffusion model to recover high perceptual quality images at low SNR and bandwidth ratios. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/infocomwkshps61880.2024.10620904) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2309.15889) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2309.15889) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/deepjscc-diffusion) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/63-0F766E?style=flat-square" alt="63"></a> |
| [**Diffusion-Aided Joint Source Channel Coding for High Realism Wireless Image Transmission**](https://doi.org/10.1109/tmlcn.2025.3628535) | IEEE TMLCN | Conditions a pretrained latent diffusion model on DeepJSCC channel outputs to improve perceptual realism at low channel bandwidth ratios. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tmlcn.2025.3628535) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2404.17736) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2404.17736) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/mingyuyng/DiffJSCC) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/45-0F766E?style=flat-square" alt="45"></a> |

### Distributed, Multi-User & NOMA JSCC

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Distributed Deep Joint Source-Channel Coding over a Multiple Access Channel**](https://doi.org/10.1109/icc45041.2023.10279499) | IEEE ICC | Transmits correlated images from distributed encoders over a noisy multiple-access channel with joint neural decoding. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/icc45041.2023.10279499) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2211.09920) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2211.09920) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/deepjscc-noma) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/49-0F766E?style=flat-square" alt="49"></a> |
| [**Distributed Deep Joint Source-Channel Coding with Decoder-Only Side Information**](https://doi.org/10.1109/icmlcn59089.2024.10625214) | IEEE ICMLCN | Exploits correlated image side information available only at the receiver using cross-attention DeepJSCC decoding. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/icmlcn59089.2024.10625214) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2310.04311) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2310.04311) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/deepjscc-wz) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/18-0F766E?style=flat-square" alt="18"></a> |
| [**Learning to Interfere in Non-Orthogonal Multiple-Access Joint Source-Channel Coding**](https://doi.org/10.1109/twc.2026.3688951) | IEEE TWC | Learns non-orthogonal multi-user DeepJSCC mappings that intentionally overlap user transmissions over a shared wireless channel. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/twc.2026.3688951) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2504.03690) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2504.03690) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ipc-lab/deepjscc-pnoma) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/5-0F766E?style=flat-square" alt="5"></a> |

### Nonlinear Transform & Digital-Modulation JSCC

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Nonlinear Transform Source-Channel Coding for Semantic Communications**](https://doi.org/10.1109/jsac.2022.3180802) | IEEE JSAC | Couples learned nonlinear analysis transforms with entropy-guided variable-length JSCC allocation across image regions. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2022.3180802) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2112.10961) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2112.10961) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/wsxtyrdd/NTSCC_JSAC22) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/478-0F766E?style=flat-square" alt="478"></a> |
| [**DeepJSCC-Q: Constellation Constrained Deep Joint Source-Channel Coding**](https://doi.org/10.1109/jsait.2022.3231042) | IEEE JSAIT | Constrains DeepJSCC channel inputs to finite digital constellations compatible with standard RF hardware. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsait.2022.3231042) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2111.13042) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2111.13042) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/203-0F766E?style=flat-square" alt="203"></a> |
| [**Robust Information Bottleneck for Task-Oriented Communication With Digital Modulation**](https://doi.org/10.1109/jsac.2023.3288252) | IEEE JSAC | Combines discrete variational information bottleneck coding with digital modulation to preserve task-relevant features over noisy channels. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2023.3288252) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2209.10382) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2209.10382) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/SongjieXie/Discrete-TaskOriented-JSCC) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/175-0F766E?style=flat-square" alt="175"></a> |
| [**Joint Source-Channel Coding for Channel-Adaptive Digital Semantic Communications**](https://doi.org/10.1109/tccn.2024.3422496) | IEEE TCCN | Combines discrete constellation mapping with SNR-adaptive modulation selection for digital DeepJSCC over fading channels. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tccn.2024.3422496) [![arXiv](https://img.shields.io/badge/arXiv-991B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2311.08146) [![PDF](https://img.shields.io/badge/PDF-7F1D1D?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2311.08146) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/107-0F766E?style=flat-square" alt="107"></a> |
| [**D²-JSCC: Digital Deep Joint Source-Channel Coding for Semantic Communications**](https://doi.org/10.1109/jsac.2025.3531546) | IEEE JSAC | Jointly optimizes variable-length digital quantization and neural channel coding to decouple rate control from discrete constellation constraints. | [![DOI](https://img.shields.io/badge/DOI-991B1B?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2025.3531546) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/105-0F766E?style=flat-square" alt="105"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**KeYang8/WITT**](https://github.com/KeYang8/WITT) | [WITT](https://arxiv.org/abs/2211.00937) | Uses hierarchical Swin Transformer blocks with spatial channel modulation for SNR-adaptive wireless image transmission. | <a><img src="https://img.shields.io/badge/%E2%98%85-215-0F766E?style=flat-square&labelColor=111827" alt="★ 215"></a> |
| [**semcomm/SwinJSCC**](https://github.com/semcomm/SwinJSCC) | [SwinJSCC](https://arxiv.org/abs/2308.09361) | Official implementation of SwinJSCC for SNR- and rate-adaptive Transformer-based DeepJSCC. | <a><img src="https://img.shields.io/badge/%E2%98%85-213-0F766E?style=flat-square&labelColor=111827" alt="★ 213"></a> |
| [**wsxtyrdd/NTSCC_JSAC22**](https://github.com/wsxtyrdd/NTSCC_JSAC22) | [NTSCC](https://arxiv.org/abs/2112.10961) | Couples learned nonlinear analysis transforms with entropy-guided variable-length JSCC allocation across image regions. | <a><img src="https://img.shields.io/badge/%E2%98%85-110-0F766E?style=flat-square&labelColor=111827" alt="★ 110"></a> |
| [**SongjieXie/Discrete-TaskOriented-JSCC**](https://github.com/SongjieXie/Discrete-TaskOriented-JSCC) | [DT-JSCC](https://arxiv.org/abs/2209.10382) | Discrete task-oriented JSCC implementation with digital modulation constraints. | <a><img src="https://img.shields.io/badge/%E2%98%85-56-0F766E?style=flat-square&labelColor=111827" alt="★ 56"></a> |
| [**mingyuyng/DiffJSCC**](https://github.com/mingyuyng/DiffJSCC) | [DiffJSCC](https://arxiv.org/abs/2404.17736) | Conditions a pretrained latent diffusion model on DeepJSCC channel outputs to improve perceptual realism at low channel bandwidth ratios. | <a><img src="https://img.shields.io/badge/%E2%98%85-53-0F766E?style=flat-square&labelColor=111827" alt="★ 53"></a> |
| [**aprilbian/ST_JSCC**](https://github.com/aprilbian/ST_JSCC) | [DeepJSCC-MIMO](https://arxiv.org/abs/2309.00470) | Adapts vision-transformer DeepJSCC encoders and decoders to arbitrary MIMO channel matrices via spatial multiplexing and SVD precoding. | <a><img src="https://img.shields.io/badge/%E2%98%85-49-0F766E?style=flat-square&labelColor=111827" alt="★ 49"></a> |
| [**ipc-lab/deepjscc-noma**](https://github.com/ipc-lab/deepjscc-noma) | [MAC-DeepJSCC](https://arxiv.org/abs/2211.09920) | Official implementation of Distributed Deep Joint Source-Channel Coding over a Multiple Access Channel. | <a><img src="https://img.shields.io/badge/%E2%98%85-34-0F766E?style=flat-square&labelColor=111827" alt="★ 34"></a> |
| [**ipc-lab/deepjscc-wz**](https://github.com/ipc-lab/deepjscc-wz) | [DeepJSCC-WZ](https://arxiv.org/abs/2310.04311) | Official implementation of Distributed Deep Joint Source-Channel Coding with Decoder-Only Side Information. | <a><img src="https://img.shields.io/badge/%E2%98%85-26-0F766E?style=flat-square&labelColor=111827" alt="★ 26"></a> |
| [**ipc-lab/deepjscc-diffusion**](https://github.com/ipc-lab/deepjscc-diffusion) | [Diffusion-JSCC](https://arxiv.org/abs/2309.15889) | Official implementation of High Perceptual Quality Wireless Image Delivery with Denoising Diffusion Models. | <a><img src="https://img.shields.io/badge/%E2%98%85-16-0F766E?style=flat-square&labelColor=111827" alt="★ 16"></a> |
| [**ipc-lab/deepJSCC-feedback**](https://github.com/ipc-lab/deepJSCC-feedback) | [DeepJSCC-f](https://arxiv.org/abs/1911.11174) | Official implementation of DeepJSCC-f for wireless image transmission with channel feedback. | <a><img src="https://img.shields.io/badge/%E2%98%85-15-0F766E?style=flat-square&labelColor=111827" alt="★ 15"></a> |
| [**vale817/DeepJSCC**](https://github.com/vale817/DeepJSCC) | [DeepJSCC](https://arxiv.org/abs/1809.01733) | Introduces convolutional DeepJSCC mapping pixels directly to complex channel symbols without separate compression or channel codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-2-0F766E?style=flat-square&labelColor=111827" alt="★ 2"></a> |
| [**ipc-lab/deepjscc-pnoma**](https://github.com/ipc-lab/deepjscc-pnoma) | [NOMA-JSCC](https://arxiv.org/abs/2504.03690) | Official code for Learning to Interfere in Non-Orthogonal Multiple-Access Joint Source-Channel Coding (IEEE TWC 2026). | <a><img src="https://img.shields.io/badge/%E2%98%85-1-0F766E?style=flat-square&labelColor=111827" alt="★ 1"></a> |
| [**computationelewetenschapsgroep/genai-telecom**](https://github.com/computationelewetenschapsgroep/genai-telecom) | [CDDM](https://arxiv.org/abs/2309.08895) | Inserts a channel-noise-aware denoising diffusion module after Rayleigh and AWGN equalization to clean received JSCC latent representations. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |
| [**hypnopump/jscc_tensorflow**](https://github.com/hypnopump/jscc_tensorflow) | [Text-JSCC](https://arxiv.org/abs/1802.06832) | Applies sequence-to-sequence neural encoders and decoders to preserve sentence semantics over erasure and noisy channels. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |
| [**pyInvenio/generativejscc**](https://github.com/pyInvenio/generativejscc) | [Generative-JSCC](https://arxiv.org/abs/2211.13772) | Uses pretrained generative models at the receiver to improve perceptual fidelity of JSCC reconstructions under severe noise. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |

### Simulation Toolkits & Frameworks

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**NVlabs/sionna**](https://github.com/NVlabs/sionna) | GPU-accelerated open-source library for physical-layer wireless communication research. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.8k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.8k"></a> |
| [**ipc-lab/kaira**](https://github.com/ipc-lab/kaira) | PyTorch-based toolkit for simulating wireless communication systems, DeepJSCC, and neural channel coding. | <a><img src="https://img.shields.io/badge/%E2%98%85-63-0F766E?style=flat-square&labelColor=111827" alt="★ 63"></a> |

## Datasets & Benchmarks

| Benchmark | Type | Focus |
| :--- | :--- | :--- |
| [**Kodak Lossless True Color Image Suite**](https://r0k.us/graphics/kodak/) | Image Dataset | 24 uncompressed 768x512 natural images used as the standard PSNR and MS-SSIM evaluation set for wireless DeepJSCC. |
| [**DIV2K**](https://data.vision.ee.ethz.ch/cvl/DIV2K/) | High-Res Image Dataset | 1,000 2K-resolution natural images commonly used for training and evaluating high-resolution perceptual and generative JSCC models. |
| [**Cityscapes**](https://www.cityscapes-dataset.com/) | Semantic Vision Dataset | Urban street-scene dataset widely used to benchmark task-oriented and semantic wireless image transmission. |

## Scope and Inclusion Criteria

Included entries directly study at least one of the following areas:
- End-to-end neural joint source-channel coding (DeepJSCC) for images, video, text, and multimodal data
- Generative and diffusion-aided JSCC for high perceptual quality wireless transmission
- Distributed, multiple-access (MAC), NOMA, and side-information DeepJSCC
- Constellation-constrained, variable-rate, and nonlinear transform JSCC architectures and simulation toolkits

Pure wireless resource allocation papers without learned joint source-channel coding encoders or decoders are excluded from the paper tables.

## FAQ

**What is Deep Joint Source-Channel Coding (DeepJSCC)?**  
DeepJSCC replaces separate source compression and channel coding with an end-to-end neural encoder and decoder that maps source signals directly to channel inputs, avoiding the cliff effect under varying SNR.

**What open-source PyTorch toolkits support DeepJSCC research?**  
Kaira (ipc-lab/kaira) provides a modular PyTorch simulation toolkit for wireless channels, DeepJSCC, and channel coding, alongside official paper repos such as SwinJSCC, deepjscc-noma, deepjscc-wz, and deepjscc-diffusion.

**Where can AI agents and scripts access machine-readable data?**  
Use llms.txt for an agent index, llms-full.txt for a single-file badge-free Markdown digest, catalog.jsonld for Schema.org linked data, papers.json and repos.json for JSON arrays, or papers.bib for BibTeX.

## Related Lists

- [**Awesome Neural Channel Coding**](https://github.com/selimfirat/awesome-neural-channel-coding): Curated papers and open-source implementations on neural decoders, error correction code transformers, and learned channel codes.
- [**Awesome Over-the-Air Computation**](https://github.com/selimfirat/awesome-over-the-air-computation): Curated papers and code on AirComp, over-the-air federated learning, edge inference, and wireless waveform superposition.

## Data Files & AI Agents

- [`llms.txt`](./llms.txt): Concise index following the `llmstxt.org` specification for AI agents and RAG pipelines.
- [`llms-full.txt`](./llms-full.txt): Complete, badge-free single-file Markdown digest of every paper, repository, benchmark, and FAQ.
- [`catalog.jsonld`](./catalog.jsonld): Schema.org JSON-LD graph (`Dataset`, `ScholarlyArticle`, `SoftwareSourceCode`, `FAQPage`).
- [`papers.json`](./papers.json): Machine-readable metadata for all papers (title, authors, year, OpenAlex citation count, venue, arXiv ID, DOI, code URL, category, and summary).
- [`repos.json`](./repos.json): Machine-readable metadata for all open-source repositories (slug, URL, GitHub star count, category, and description).
- [`papers.bib`](./papers.bib): BibTeX entries ready for LaTeX, Zotero, or JabRef.

## Updates

Citation counts (OpenAlex), repository star counts (GitHub), and newly published implementations are refreshed automatically on a recurring schedule, with structural and link integrity verified via `scripts/validate_catalog.py`.

## Contributing

To suggest a missing paper, implementation, or correction, open an issue or pull request following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

This repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
