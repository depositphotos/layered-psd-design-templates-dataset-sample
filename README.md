<!--
  DATASET CARD TEMPLATE. Replace every {{PLACEHOLDER}} below, then DELETE THIS COMMENT BEFORE PUBLISHING.

  Placeholders:
    {{DATASET_NAME}}    Human-readable dataset name, e.g. Traffic
    {{REPO_NAME}}       This repository's name, e.g. traffic-dataset-sample (used in the UTM link)
    {{OVERVIEW}}        2-3 sentences: what is in the sample
    {{USE_CASES}}       Bullet list of model tasks / use cases
    {{SUBFOLDER_1}}, {{SUBFOLDER_2}}            Names of subfolders inside data/ (add or remove lines as needed)
    {{SUBFOLDER_1_DESC}}, {{SUBFOLDER_2_DESC}}  One-line description of each subfolder
    {{FILE_COUNT}}      Total number of image files in data/
    {{TOTAL_SIZE}}      Total size of data/, e.g. 120 MB
    {{HF_URL}}          Hugging Face dataset URL
    {{KAGGLE_URL}}      Kaggle dataset URL

  Rule: delete this comment before publishing.
-->

# DepositPhotos {{DATASET_NAME}} Dataset (Sample)

> [!NOTE]
> This is a free sample of a larger commercially licensed dataset. Need the full dataset or a custom collection?
> [Get the full dataset](https://depositphotos.com/ai-training-data/image-datasets/?utm_source=github&utm_medium=dataset_sample&utm_campaign={{REPO_NAME}}) or contact us at datasets@vista.com.

## Overview

{{OVERVIEW}}

All assets are reviewed by DepositPhotos moderation.

**Use cases:**

{{USE_CASES}}

## Dataset structure

```
.
├── README.md
├── LICENSE.md
├── metadata.csv
└── data/
    ├── {{SUBFOLDER_1}}/    # {{SUBFOLDER_1_DESC}}
    └── {{SUBFOLDER_2}}/    # {{SUBFOLDER_2_DESC}}
```

- Number of files: {{FILE_COUNT}}
- Total size: {{TOTAL_SIZE}}

## Metadata fields

`metadata.csv` has one row per image.

| Column | Description |
|---|---|
| `file_name` | Path to the image relative to `metadata.csv`, e.g. `data/{{SUBFOLDER_1}}/123456789.jpg` |
| `deposit_item_id` | DepositPhotos item ID |
| `description` | Item description |
| `title` | Item title |
| `keywords` | Keywords describing the item |
| `type` | Item type (e.g. photo) |
| `height` | Image height in pixels |
| `width` | Image width in pixels |
| `extension` | File extension, e.g. `jpg` |
| `available_for_ai_training` | Whether the item is licensed for AI training |
| `user_id` | DepositPhotos contributor ID |

## Explore the sample

See LICENSE.md for permitted use.

With pandas and Pillow:

```python
import pandas as pd
from PIL import Image

df = pd.read_csv("metadata.csv")
print(df.head())

row = df.iloc[0]
image = Image.open(row["file_name"])
print(row["title"], image.size)
```

With Hugging Face `datasets`:

```python
from datasets import load_dataset

ds = load_dataset("imagefolder", data_dir=".")
print(ds["train"][0])
```

## Also available on

- Hugging Face: {{HF_URL}}
- Kaggle: {{KAGGLE_URL}}

## License

See [LICENSE.md](LICENSE.md).

## About DepositPhotos

DepositPhotos provides commercially licensed AI training data, including image, video, audio and multimodal datasets with detailed metadata. Every dataset is built from licensed content with relevant model and property releases where applicable.

Learn more: [DepositPhotos AI training data](https://depositphotos.com/ai-training-data.html)
