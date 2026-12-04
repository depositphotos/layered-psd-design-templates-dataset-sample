# DepositPhotos Layered PSD Design Templates Dataset (Sample)

> [!NOTE]
> This is a free sample of a larger commercially licensed dataset. Need the full dataset or a custom collection?
> [Get the full dataset](https://depositphotos.com/ai-training-data/image-datasets/?utm_source=github&utm_medium=dataset_sample&utm_campaign=layered-psd-design-templates-dataset-sample) or contact us at datasets@vista.com.

## Overview

A curated sample of 100 layered PSD design templates for social media and marketing from the DepositPhotos library. The templates cover 23 categories, such as Beauty, Holidays & Celebration, Fashion & Style and Travel & Tourism, and 12 formats, such as Facebook ads and covers, Instagram posts and stories, YouTube thumbnails, Pinterest pins, email headers and US posters. Every template comes with a PNG preview, a title, keywords, its category, format and canvas size.

All assets are reviewed by DepositPhotos moderation.

**Use cases:**

- Graphic design and layout generation
- Layer-aware image editing and decomposition
- Template, category and format classification
- Design captioning and image-to-text models
- Text-to-design and other generative models

## Dataset structure

```
.
├── README.md
├── LICENSE.md
├── metadata.csv
└── data/
    ├── psd/         # 100 layered PSD templates, <template_id>.psd
    └── previews/    # PNG preview of each template, <template_id>.png
```

- Number of files: 200 (100 PSD templates and 100 PNG previews)
- Total size: 0.9 GB

## Metadata fields

`metadata.csv` has one row per template.

| Column | Description |
|---|---|
| `file_name` | Path to the PSD file relative to `metadata.csv`, e.g. `data/psd/5b7162e61cc8aa54295e9a25.psd` |
| `deposit_item_id` | DepositPhotos item ID (empty: the templates are identified by `template_id`) |
| `description` | Item description (empty for this sample) |
| `title` | Template title |
| `keywords` | Keywords describing the item |
| `type` | Item type (`template`) |
| `height` | Canvas height in pixels |
| `width` | Canvas width in pixels |
| `extension` | File extension (`psd`) |
| `available_for_ai_training` | Whether the item is licensed for AI training |
| `user_id` | DepositPhotos contributor ID (empty for this sample) |
| `template_id` | Template ID, also the file name of the PSD and its preview |
| `category` | Theme of the template, e.g. `Travel & Tourism` |
| `format` | Target placement, e.g. `Facebook AD`, `Instagram Story`, `Poster US` |
| `preview_file` | Path to the PNG preview, e.g. `data/previews/5b7162e61cc8aa54295e9a25.png` |

## Explore the sample

See LICENSE.md for permitted use.

With pandas and Pillow:

```python
import pandas as pd
from PIL import Image

df = pd.read_csv("metadata.csv")
print(df.head())

row = df.iloc[0]
preview = Image.open(row["preview_file"])
print(row["title"], row["format"], preview.size)
```

To work with the layers, open the PSD with a library such as [psd-tools](https://github.com/psd-tools/psd-tools):

```python
from psd_tools import PSDImage

psd = PSDImage.open(row["file_name"])
for layer in psd:
    print(layer.name, layer.kind)
```

## Also available on

- Hugging Face: https://huggingface.co/datasets/Depositphotos/Layered_PSD_design_templates

## License

See [LICENSE.md](LICENSE.md).

## About DepositPhotos

DepositPhotos provides commercially licensed AI training data, including image, video, audio and multimodal datasets with detailed metadata. Every dataset is built from licensed content with relevant model and property releases where applicable.

Learn more: [DepositPhotos AI training data](https://depositphotos.com/ai-training-data.html)
