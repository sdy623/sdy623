<!-- portfolio:start -->

![Blue and cyan signal lines](assets/signal.png)

# sdy623

**Machine learning & software engineering**

[Website](https://nbsyc.com/en/) · [Projects](https://nbsyc.com/en/projects/) · [Research](https://nbsyc.com/en/research/) · [Kaggle](https://www.kaggle.com/jaxa623)

<a href="https://nbsyc.com/en/skills/"><img src="assets/stack.png" width="464" alt="Python, PyTorch, OpenCV, C++, CUDA, TypeScript, Vue 3, React, Electron, SQLite, Docker, Git"></a>

## Open source

**[OpenCV contrib #3726](https://github.com/opencv/opencv_contrib/pull/3726)** · I traced a CUDA 12.4 build failure to an NPP API change from `int*` to `size_t*`. OpenCV merged my C++ patch, which keeps older CUDA versions working and checks for overflow before converting the buffer size back to `int`.

- [GroundingDINO #229](https://github.com/IDEA-Research/GroundingDINO/pull/229) — Added a Conda environment file so contributors can reproduce the development setup.
- [torchsde / conda-forge #5](https://github.com/conda-forge/torchsde-feedstock/pull/5) — Fixed Windows dependencies and import checks in the conda-forge recipe.
- [DisplayCAL #245](https://github.com/eoyilmaz/displaycal-py3/pull/245) — Added sRGB, Adobe RGB and DCI-P3 gamut coverage to the ICC profile viewer.

## Research

**[BART-Disaster-X](https://github.com/sdy623/BART-Disaster-X)** · [Paper](https://doi.org/10.1016/j.rsase.2026.102174) · [Inference service design](https://nbsyc.com/en/projects/bart/#inference-plan)

I compared BERT and BART on 12 labels covering disaster type, relevance and informativeness in posts on X. The repository includes PyTorch code for training, evaluation and inference.

**Reef fish distribution** · I combine fish observations with ocean data to forecast how fish distributions around coral reefs change from month to month.

## Applications

| Project | Tools | What I built |
| --- | --- | --- |
| [Basketball Scoreboard](https://github.com/sdy623/basketball-scoreboard) | Vue 3, TypeScript, Electron | Separate WebSocket topics for scores and game time let the operator correct a score without stopping the clock. |
| [Subsmith Toolbox](https://nbsyc.com/en/projects/subsmith/) | React, TypeScript, Python | A prototype that tracks unfamiliar words separately from missed speech and turns subtitle clips into Anki cards. |
| [YOLO × TensorRT](https://nbsyc.com/en/projects/inference/) | Python, TensorRT, CuPy | A video filter that runs YOLO on each frame. I tested passing CuPy arrays directly to OpenCV for preprocessing. |

<!-- portfolio:end -->
