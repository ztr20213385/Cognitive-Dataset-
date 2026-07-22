# Cognitive Dataset (认知数据集)

A large-scale, bilingual (Chinese & English) dataset for studying **personality traits** and **cognitive biases** expressed in user comments on news articles.

## Overview

This dataset contains news articles paired with human-written comments, each annotated with either a **Big Five personality trait** dimension or a **cognitive bias** label. It is designed to support research in:

- Personality detection from text
- Cognitive bias identification and classification
- Opinion mining and stance analysis
- Cross-lingual psycholinguistic modeling
- Explainable AI for psychological text analysis

## Dataset Statistics

| Subset | Task | Labels | Entries (per language) | Total |
|--------|------|--------|------------------------|-------|
| **PS** | Personality Traits | 10 | 11,400 | 22,800 |
| **CB** | Cognitive Biases | 38 | 43,320 | 86,640 |
| **News** | Raw source articles | — | 1,140 | 1,140 |

### Train/Test Split

| Subset | Language | Train | Test |
|--------|----------|-------|------|
| PS | zh | 9,120 | 2,280 |
| PS | en | 9,119 | 2,280 |
| CB | zh | 34,656 | 8,664 |
| CB | en | 34,656 | 8,664 |

> Split ratio: **80% train / 20% test**. Each label has an equal number of entries (1,140 per label), ensuring a balanced distribution.

## Directory Structure

```
dataset/
├── news_with_title.jsonl      # Raw news articles (1,140 entries)
├── ps/                         # Personality Traits dataset
│   ├── zh/
│   │   ├── dataset.jsonl       # Full Chinese PS dataset (11,400)
│   │   ├── train.jsonl         # Training split (9,120)
│   │   └── test.jsonl          # Test split (2,280)
│   └── en/
│       ├── dataset.jsonl       # Full English PS dataset (11,399)
│       ├── train.jsonl         # Training split (9,119)
│       └── test.jsonl          # Test split (2,280)
└── cb/                         # Cognitive Bias dataset
    ├── zh/
    │   ├── dataset.jsonl       # Full Chinese CB dataset (43,320)
    │   ├── train.jsonl         # Training split (34,656)
    │   └── test.jsonl          # Test split (8,664)
    └── en/
        ├── dataset.jsonl       # Full English CB dataset (43,320)
        ├── train.jsonl         # Training split (34,656)
        └── test.jsonl          # Test split (8,664)
```

## Data Format

Each entry is a JSON object in JSONL format with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | The title of the news article |
| `news` | string | The full text of the news article |
| `comment` | string | A human-written comment responding to the news |
| `reason` | string | Explanation of why this comment reflects the given label |
| `summary` | string | A concise summary of the comment |
| `label` | string | The annotated label (personality trait or cognitive bias) |
| `number` | integer | Index number within the label class (0–1139) |

### Example Entry

```json
{
  "title": "South Korea's October Exports Post First Negative Growth, Sparking Global Economic Concerns",
  "news": "November 1, 2024: South Korea's official data shows...",
  "comment": "The slowdown in South Korea's export growth...",
  "reason": "I tend to see the positive side, especially when facing challenges...",
  "summary": "Despite the slowdown in South Korea's exports, the semiconductor industry still shows strong growth potential...",
  "label": "Positive Extraversion",
  "number": 0
}
```

## Task Definitions

### PS — Personality Traits (Big Five Model)

Based on the **Big Five (OCEAN)** personality model, each comment is labeled with a trait dimension and its valence (positive or negative):

| # | Label (Chinese) | Label (English) | Dimension | Valence |
|---|-----------------|-----------------|-----------|---------|
| 0 | 正向外倾性 | Positive Extraversion | Extraversion | Positive |
| 1 | 负向外倾性 | Negative Extraversion | Extraversion | Negative |
| 2 | 正向宜人性 | Positive Agreeableness | Agreeableness | Positive |
| 3 | 负向宜人性 | Negative Agreeableness | Agreeableness | Negative |
| 4 | 正向尽责性 | Positive Conscientiousness | Conscientiousness | Positive |
| 5 | 负向尽责性 | Negative Conscientiousness | Conscientiousness | Negative |
| 6 | 正向神经质 | Positive Neuroticism | Neuroticism | Positive |
| 7 | 负向神经质 | Negative Neuroticism | Neuroticism | Negative |
| 8 | 正向开放性 | Positive Openness | Openness | Positive |
| 9 | 负向开放性 | Negative Openness | Openness | Negative |

> **10 classes**, 1,140 entries each. The "Positive Neuroticism" label refers to **emotional stability** (low neuroticism), while "Negative Neuroticism" corresponds to high neuroticism.

### CB — Cognitive Biases

Comments are annotated with one of **38 cognitive biases**. Each bias has 1,140 entries:

| # | Label (Chinese) | Label (English) |
|---|-----------------|-----------------|
| 0 | 确认偏差 | Confirmation Bias |
| 1 | 锚定偏差 | Anchoring Bias |
| 2 | 框架效应 | Framing Effect |
| 3 | 选择性感知偏差 | Selective Perception Bias |
| 4 | 基本归因错误 | Fundamental Attribution Error |
| 5 | 真相幻觉效应 | Illusory Truth Effect |
| 6 | 信念偏差 | Belief Bias |
| 7 | 可获得性偏差 | Availability Bias |
| 8 | 损失厌恶 | Loss Aversion |
| 9 | 过度自信偏差 | Overconfidence Bias |
| 10 | 动机性推理 | Motivated Reasoning |
| 11 | 防御性归因 | Defensive Attribution |
| 12 | 群体内偏差 | In-group Bias |
| 13 | 现状偏差 | Status Quo Bias |
| 14 | 邓宁-克鲁格效应 | Dunning-Kruger Effect |
| 15 | 选择性曝光 | Selective Exposure |
| 16 | 认知失调 | Cognitive Dissonance |
| 17 | 道德运气 | Moral Luck |
| 18 | 敌意媒体效应 | Hostile Media Effect |
| 19 | 意识形态偏差 | Ideological Bias |
| 20 | 光环效应 | Halo Effect |
| 21 | 逆火效应 | Backfire Effect |
| 22 | 错误的共识 | False Consensus |
| 23 | 天真现实主义 | Naïve Realism |
| 24 | 外群体同质性偏差 | Out-group Homogeneity Bias |
| 25 | 显著性偏差 | Salience Bias |
| 26 | 购买后合理化 | Post-Purchase Rationalization |
| 27 | 向下比较偏差 | Downward Comparison Bias |
| 28 | 公正世界假说 | Just-World Hypothesis |
| 29 | 可用性级联 | Availability Cascade |
| 30 | 幸存者偏差 | Survivorship Bias |
| 31 | 记忆偏差 | Memory Bias |
| 32 | 防御性偏差 | Defensive Bias |
| 33 | 地域偏差 | Regional Bias |
| 34 | 朴素犬儒主义 | Naïve Cynicism |
| 35 | 第三人称效应 | Third-Person Effect |
| 36 | 顺序效应 | Order Effect |
| 37 | 成长信念 | Growth Mindset |

## News Articles

The `news_with_title.jsonl` file contains 1,140 news articles with fields:

| Field | Description |
|-------|-------------|
| `date` | Publication date |
| `title` | News article title |
| `news` | Full article text (usually in Chinese) |

These articles serve as the source material for all comments across both PS and CB datasets.

## Usage

### Loading the Data

```python
import json

def load_jsonl(filepath):
    data = []
    with open(filepath, 'r', encoding='utf-8') as f:
        for line in f:
            data.append(json.loads(line.strip()))
    return data

# Load Chinese PS training set
train_ps_zh = load_jsonl("dataset/ps/zh/train.jsonl")

# Load English CB test set
test_cb_en = load_jsonl("dataset/cb/en/test.jsonl")
```

### Label Distribution

Both the PS and CB datasets are perfectly balanced — each label class has exactly 1,140 entries. This eliminates class imbalance concerns and simplifies evaluation.

```python
from collections import Counter

labels = [entry['label'] for entry in dataset]
print(Counter(labels))  # All labels appear exactly 1,140 times
```

## License

This dataset is provided for research purposes. Please cite this repository if you use the data in your work.

## Citation

```bibtex
@misc{cognitive-dataset,
  title     = {Cognitive Dataset: A Bilingual Dataset for Personality Traits and Cognitive Bias Classification},
  year      = {2025},
  url       = {[https://github.com/your-repo/cognitive-dataset](https://github.com/ztr20213385/Cognitive-Dataset-)}
}
```
