# Dataset Information

## Name
Deepfake-and-real-images-validation

## Source
- Link: https://huggingface.co/datasets/JamieWithofs/Deepfake-and-real-images-validation
- Uploaded by: Hugging Face user JamieWithofs
- License: Not specified (the dataset card is empty). For this reason the
  dataset is not redistributed in this repository; it is loaded directly
  from Hugging Face.

## Size
- 2,041 images (226 MB)
- One split only: "validation"

## Main Features
| Column | Description |
|--------|-------------|
| image  | face image (600 px wide) |
| label  | 0 = Fake, 1 = Real |

## Why This Dataset
["This datasets is small in size which helps to load and run the programmme smoothly. It contains images of person with both deep fake and real having highresolution "]

## Preprocessing
[ resized images to 224x224, normalized pixels ]

## How to Access
```python
from datasets import load_dataset
dataset = load_dataset("JamieWithofs/Deepfake-and-real-images-validation")
```
