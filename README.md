<!-- SECOURSES:START -->
<div align="center">

# SageAttention on Windows: Faster Attention for ComfyUI

**Quantized attention that speeds up image and video models, in the woct0rdho version made for Windows wheels. SECourses installers set it up without a compiler.**

<a href="https://www.patreon.com/posts/105023709"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ComfyUI Auto Installer: 1-Click Windows, Linux &amp; Cloud With Presets"></a>
<a href="https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=c3gEoAyL2IE"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [woct0rdho/SageAttention](https://github.com/woct0rdho/SageAttention)

SageAttention, developed by the thu-ml team, speeds up the attention step of diffusion models through quantization. The woct0rdho fork, which this copy follows, makes it easy to build wheels for Windows and for many Python, PyTorch and CUDA versions.

The SECourses ComfyUI Auto Installer adds a ready SageAttention wheel, and its start files switch it on with `--use-sage-attention`. Many other SECourses apps for image, video and 3D models install it as well.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=c3gEoAyL2IE"><img src="https://img.youtube.com/vi/c3gEoAyL2IE/maxresdefault.jpg" width="100%" alt="SwarmUI vs ComfyUI: Same ComfyUI Power With a Far Easier Interface for AI Images"></a><br><a href="https://www.youtube.com/watch?v=c3gEoAyL2IE"><b>SwarmUI vs ComfyUI: Same ComfyUI Power With a Far Easier Interface for AI Images</b></a><br><a href="https://furkangozukara.com/videos/forget-comfyui-s-complexity-this-tool-changes-everything/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><img src="https://img.youtube.com/vi/nxsCBTcCVp4/maxresdefault.jpg" width="100%" alt="Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows"></a><br><a href="https://www.youtube.com/watch?v=nxsCBTcCVp4"><b>Open a Preset, Press Run: Your First FLUX 3 Klein Image in ComfyUI on Windows</b></a><br><a href="https://furkangozukara.com/videos/comfyui-for-beginners-install-it-then-create-and-edit-ai-images-with/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ptuLL0C72Ms"><img src="https://img.youtube.com/vi/ptuLL0C72Ms/maxresdefault.jpg" width="100%" alt="Old Manual AI Setup vs New 1-Click Installer: CUDA, cuDNN, Python and VS Build Tools on Windows"></a><br><a href="https://www.youtube.com/watch?v=ptuLL0C72Ms"><b>Old Manual AI Setup vs New 1-Click Installer: CUDA, cuDNN, Python and VS Build Tools on Windows</b></a><br><a href="https://furkangozukara.com/videos/stop-installing-cuda-and-python-by-hand-one-click-gets-your-pc-ready/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/): ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models.
- [ComfyUI 1-Click Installer With Sage Attention on Windows: Install, Launch and Update](https://furkangozukara.com/guides/comfyui-1-click-install-sage-attention-windows/): Install ComfyUI on Windows with the 1-click installer: Sage Attention, Triton, xFormers and Flash Attention on Torch 2.13 and CUDA 13, plus launch flags.
- [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/): Fix CUDA and C++ build errors in Python AI apps on Windows: set up Visual Studio, MSVC, CUDA 13.1 and 12.9.1, cuDNN, Python and PATH order the right way.
- [PC Setup, CUDA and Troubleshooting](https://furkangozukara.com/topics/pc-setup/): Make your PC AI-ready: the Windows and Ubuntu requirements installers, fixes for CUDA and C++ build errors, pre-compiled libraries, Hugging Face errors and installation tips.

## 🧩 Related SECourses apps and posts

- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))
- **[Pre-Compiled Flash Attention & xFormers Wheels + CUDA Archs Guide](https://www.patreon.com/posts/159064759)**: Pre-compiled AI library wheels for Windows and Linux, such as Flash Attention 2.8.4 for Torch 2.11 and CUDA 13, built with the right CUDA archs for each GPU. ([guide](https://furkangozukara.com/apps/pre-compiled-flash-attention-xformers-wheels-cuda-archs-guide/))
- **[Wan 2.1 Windows App Now Supports Sage Attention, 37% Faster](https://www.patreon.com/posts/125126867)**: SECourses Wan 2.1 Windows app now runs with Sage Attention, 37% faster than Flash Attention, and is 1-click to install into a Python 3.10 venv without WSL. ([guide](https://furkangozukara.com/apps/wan-2-1-windows-app-now-supports-sage-attention-37-faster/))

## ❓ Questions and answers

**How do I install SageAttention for ComfyUI on Windows?**

The [ComfyUI Auto Installer](https://www.patreon.com/posts/105023709) installs a ready wheel that matches its PyTorch and CUDA versions, so you do not need to compile anything.

**How do I turn SageAttention on in ComfyUI?**

Start ComfyUI with the argument `--use-sage-attention`.

**Can SageAttention lower the quality?**

With some models it can. If a result looks wrong, start ComfyUI without the argument and compare.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# [SageAttention](https://github.com/thu-ml/SageAttention) fork for Windows wheels and easy installation

This repo makes it easy to build SageAttention for multiple Python, PyTorch, and CUDA versions, then distribute the wheels to other people.

The latest wheels support GTX 16xx, RTX 20xx/30xx/40xx/50xx, V100, A100, H100, AGX Orin (sm70/75/80/86/87/89/90/120). There are also reports that it works with B200 (sm100) and DGX Spark (sm121), but I did not bundle these kernels in the wheels, and you need to build from source.

## Installation

1. Know how to use pip to install packages in the correct Python environment, see https://github.com/woct0rdho/triton-windows
2. Install triton-windows
3. Install a wheel in the release page: https://github.com/woct0rdho/SageAttention/releases
    * Unlike triton-windows, you need to manually choose a wheel in the GitHub release page for SageAttention
    * Choose the wheel for your PyTorch version. For example, 'torch2.7.0' in the filename
        * The torch minor version (2.6/2.7 ...) must be correct, but the patch version (2.7.0/2.7.1 ...) can be different from yours
    * No need to worry about the CUDA minor version (12.8/12.9 ...). It can be different from yours, because SageAttention does not yet use any breaking API
        * But there is a difference between CUDA 12 and 13
    * No need to worry about the Python minor version (3.10/3.11 ...). The recent wheels use Python Stable ABI (also known as ABI3) and have `cp39-abi3` in the filenames, so they support Python >= 3.9

If you see any error, please open an issue at https://github.com/woct0rdho/SageAttention/issues

Recently we've simplified the installation by a lot. There is no need to install Visual Studio or CUDA toolkit to use Triton and SageAttention (unless you want to step into the world of building from source)

## Use notes

Before using SageAttention in larger projects like ComfyUI, please run [test_sageattn.py](https://github.com/woct0rdho/SageAttention/blob/main/tests/test_sageattn.py) to test if SageAttention itself works.

To use SageAttention in ComfyUI, you just need to add `--use-sage-attention` when starting ComfyUI.

Some recent models, such as Wan and Qwen-Image, may produce black or noise output when SageAttention is used, because some intermediate values overflow SageAttention's quantization. In this case, you may use the `PatchSageAttentionKJ` node in KJNodes, and choose `sageattn_qk_int8_pv_fp16_cuda`, which is the least likely to overflow.

Also, if you want to run Flux or Qwen-Image, try [Nunchaku](https://github.com/mit-han-lab/ComfyUI-nunchaku) if you haven't. It's faster and more accurate than GGUF Q4_0 + SageAttention.

If you want to run Wan, try [RadialAttention](https://github.com/woct0rdho/ComfyUI-RadialAttn) if you haven't. It's also faster than SageAttention.

## Build from source

(This is for developers)

If you need to build and run SageAttention on your own machine:
1. Install Visual Studio (MSVC and Windows SDK), and CUDA toolkit
2. Clone this repo
   * Checkout `abi3_stable` branch if you want ABI3 and libtorch stable ABI, which supports PyTorch >= 2.9
   * Checkout `abi3` branch if you want ABI3, which supports PyTorch >= 2.4
   * The purpose of ABI3 and libtorch stable ABI is to avoid building many wheels. There is no functional difference from the main branch
4. Install the dependencies in [`pyproject.toml`](https://github.com/woct0rdho/SageAttention/blob/main/pyproject.toml), include the correct torch version such as `torch 2.7.1+cu128`
5. Run `python setup.py install --verbose` to install directly, or `python setup.py bdist_wheel --verbose` to build a wheel. This avoids the environment checks of pip

## Dev notes

* The wheels are built using the [workflow](https://github.com/woct0rdho/SageAttention/blob/main/.github/workflows/build-sageattn.yml)
    * It's tricky to specify both torch (with index URL at download.pytorch.org ) and pybind11 (not in that index URL) in an isolated build environment. The easiest way I could think of is to use [simpleindex](https://github.com/uranusjr/simpleindex)
* CUDA kernels for sm80/89/90 are bundled in the wheels, and also sm120 for CUDA >= 12.8
* For RTX 20xx, SageAttention 2 runs Triton kernels, which are the same as SageAttention 1. If you want to help improve the CUDA kernels for RTX 20xx, you may see https://github.com/Ph0rk0z/SageAttention2/tree/updates
* The wheels do not use CXX11 ABI
* We cannot publish the wheels to PyPI, because PyPI does not support multiple PyTorch/CUDA variants for the same version of SageAttention. Some people are working on this, see https://astral.sh/blog/introducing-pyx and https://wheelnext.dev/proposals/pepxxx_wheel_variant_support/
