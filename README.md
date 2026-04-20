# Mind's Eye: A Benchmark of Visual Abstraction, Transformation and Composition for Multimodal LLMs

> Unofficial implementation scaffold — arXiv:2604.16054

[![arXiv](https://img.shields.io/badge/arXiv-2604.16054-b31b1b.svg)](https://arxiv.org/abs/2604.16054)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()

## Paper

**Mind's Eye: A Benchmark of Visual Abstraction, Transformation and Composition for Multimodal LLMs**  
Rohit Sinha, Aditya Kanade, Sai Srinivas Kancheti, Vineeth N Balasubramanian, Tanuja Ganu  
[https://arxiv.org/abs/2604.16054](https://arxiv.org/abs/2604.16054)

### Abstract

Multimodal large language models (MLLMs) have achieved impressive progress on vision
language benchmarks, yet their capacity for visual cognitive and visuospatial reasoning
remains less understood. We introduce "Mind's Eye", a multiple-choice benchmark of eight
visuo-cognitive tasks inspired by classic human intelligence tests and organized under a
novel "A-R-T" taxonomy: Abstraction, Relation, and Transformation. The tasks probe core
processes of fluid intelligence such as pattern induction, analogical relation mapping,
and mental transformation. We evaluate a diverse suite of closed-source and open-source
MLLMs and compare their performance with human participants. Humans achieve 80% accuracy,
while top performing MLLMs remain below 50%. Error analysis reveals failures in: (i)
visual attention allocation, (ii) internal perceptual manipulation, and (iii) weak
abstraction of underlying visual concepts. Our findings suggest that current MLLMs exhibit
limited visuospatial reasoning capabilities, when compared with human participants,
highlighting the need for more cognitively grounded evaluation frameworks.

---

## Overview

This repository provides a structured implementation scaffold for the above paper.
The core algorithms are stubbed out — contributions to complete the implementation are welcome.

## Project Structure

```
.
├── main.py              # Entry point (train / eval / infer)
├── requirements.txt     # Python dependencies
├── config.yaml          # Hyperparameter config
├── data/                # Dataset directory (not included)
└── outputs/             # Training outputs
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Train (stub — implement main.py first)
python main.py --mode train --config config.yaml

# Eval
python main.py --mode eval --checkpoint outputs/checkpoints/best.pt
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Model architecture | 🚧 Stub | See `Model.forward()` in main.py |
| Training loop | 🚧 Stub | See `train()` in main.py |
| Data loading | 🚧 Stub | See `load_data()` in main.py |
| Evaluation | 🚧 Stub | See `Model.evaluate()` in main.py |

## Citation

```bibtex
@article{minds2026,
  title={Mind's Eye: A Benchmark of Visual Abstraction, Transformation and Composition for Multimodal LLMs},
  author={Rohit Sinha and Aditya Kanade and Sai Srinivas Kancheti and Vineeth N Balasubramanian and Tanuja Ganu},
  journal={arXiv preprint arXiv:2604.16054},
  year={2026}
}
```

## License

MIT
