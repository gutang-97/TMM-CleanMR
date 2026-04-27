# CleanMR: Cleaning Redundancy for Multimodal Recommendation

This is the PyTorch implementation for our paper **CleanMR** (Submitted to TMM).

## Framework
![CleanMR Architecture](./figure/framework.jpg)

## Environment

Main dependencies:

- `torch==2.0.1`
- `torch-scatter==2.1.1`
- `python==3.9.16`
- `numpy==1.24.3`

Full Environment Setup

You can install all dependencies using:

```bash
pip install -r requirements.txt
```
## Datasets
The data processing pipeline is fully consistent with [MMRec](https://github.com/enoche/MMRec). 

Processed data can be downloaded from [Clothing/Sports/Baby](https://drive.google.com/drive/folders/1BxObpWApHbGx9jCQGc8z52cV3t9_NE0f?usp=sharing). 

For raw data processing, please refer to [MMRec](https://github.com/enoche/MMRec).

## Training and Evaluation
1. Place the dataset (e.g., clothing) into `./data/`.
2. Run the training script:
```bash
bash run.sh
```

