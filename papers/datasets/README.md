# Story Generation Datasets

This directory contains datasets for the Instruct-StoryMix research project. **Data files are NOT committed to git due to size.** Follow the download instructions below to obtain the datasets locally.

## Dataset Overview

We recommend using the following datasets for story decomposition and synthetic data generation research:

| Dataset | Source | Size | Task | License |
|---------|--------|------|------|---------|
| TinyStories | HuggingFace | ~2.1M stories | Synthetic story generation | MIT |
| SimpleStories | HuggingFace | ~2M stories | Parameterized story generation | Apache 2.0 |
| ROCStories | HuggingFace | ~100K stories | Story completion | Research use |
| WritingPrompts | HuggingFace | ~300K stories | Prompt-based story generation | Research use |

---

## 1. TinyStories Dataset

### Overview
- **Source**: https://huggingface.co/datasets/roneneldan/TinyStories
- **Size**: ~2.1 million synthetic short stories
- **Format**: HuggingFace Dataset
- **Task**: Story generation with limited vocabulary
- **Paper**: https://arxiv.org/abs/2305.07759
- **License**: MIT
- **Description**: Synthetically generated stories by GPT-3.5 and GPT-4 using only a small vocabulary. Includes metadata and generation prompts. Excellent for studying synthetic data generation approaches.

### Download Instructions

**Using HuggingFace (recommended):**

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("roneneldan/TinyStories")

# Save to disk for offline use
dataset.save_to_disk("datasets/tinystories")

# Dataset splits:
# dataset['train'] - main training data
# dataset['validation'] - validation set
```

**Alternative - Download specific files:**

```bash
# Install huggingface-cli if needed
pip install huggingface_hub

# Download the full dataset archive
huggingface-cli download roneneldan/TinyStories --repo-type dataset --local-dir datasets/tinystories
```

### Loading the Dataset

Once downloaded, load with:

```python
from datasets import load_from_disk

dataset = load_from_disk("datasets/tinystories")

# Access stories
for example in dataset['train'].select(range(10)):
    print(example['text'])
```

### Sample Data

Example story from TinyStories:
```
Once upon a time, there was a little girl named Lily. She loved to play outside in the sunshine. One day, she saw a big, red ball in the park. She ran to get it and threw it high in the air. The ball went up, up, up and then came down. Lily caught it and smiled. She was so happy to play with her new ball.
```

### Key Features
- Simple vocabulary (designed for small language models)
- Short story format (typically 50-200 words)
- Includes metadata on generation prompts
- Multiple versions available (GPT-3.5 + GPT-4, GPT-4 only)

---

## 2. SimpleStories Dataset

### Overview
- **Source**: https://huggingface.co/datasets/SimpleStories/SimpleStories
- **Size**: >2 million stories (English + Japanese)
- **Format**: HuggingFace Dataset
- **Task**: Parameterized synthetic story generation
- **Paper**: https://arxiv.org/abs/2504.09184
- **License**: Apache 2.0
- **Description**: Parameterized synthetic text generation with annotations for theme, topic, style, and narrative features. Higher diversity than TinyStories through seeded generation.

### Download Instructions

**Using HuggingFace (recommended):**

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("SimpleStories/SimpleStories")

# Save to disk for offline use
dataset.save_to_disk("datasets/simplestories")

# Access English and Japanese versions
# dataset['train'] - training data with annotations
```

**Alternative:**

```bash
huggingface-cli download SimpleStories/SimpleStories --repo-type dataset --local-dir datasets/simplestories
```

### Loading the Dataset

```python
from datasets import load_from_disk

dataset = load_from_disk("datasets/simplestories")

# Access annotated stories
for example in dataset['train'].select(range(10)):
    print(f"Theme: {example.get('theme', 'N/A')}")
    print(f"Topic: {example.get('topic', 'N/A')}")
    print(f"Style: {example.get('style', 'N/A')}")
    print(f"Story: {example['text']}\n")
```

### Sample Data

Example annotated story:
```json
{
  "text": "Sarah walked through the misty forest...",
  "theme": "Adventure",
  "topic": "Forest exploration",
  "style": "Descriptive",
  "narrative_feature": "First-person perspective"
}
```

### Key Features
- **Story annotations**: theme, topic, style, narrative features
- **Higher diversity**: Parameterized prompts create more varied content
- **Multilingual**: English and Japanese versions
- **Open source**: Generation code available on GitHub

### Generation Code

The dataset generation code is available at:
- https://github.com/simple-stories/simple_stories_generate

---

## 3. ROCStories Dataset

### Overview
- **Source**: https://huggingface.co/datasets/Ximing/ROCStories
- **Size**: ~100,000 five-sentence stories
- **Format**: HuggingFace Dataset
- **Task**: Story completion, commonsense reasoning
- **License**: Research use only
- **Description**: Stories about everyday events requiring commonsense reasoning. Each story has exactly 5 sentences.

### Download Instructions

**Using HuggingFace:**

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("Ximing/ROCStories")

# Save to disk
dataset.save_to_disk("datasets/rocstories")
```

### Loading the Dataset

```python
from datasets import load_from_disk

dataset = load_from_disk("datasets/rocstories")

# Access 5-sentence stories
for example in dataset['train'].select(range(5)):
    print(f"Story {example.get('storyid', '')}:")
    print(f"1. {example.get('sentence1', '')}")
    print(f"2. {example.get('sentence2', '')}")
    print(f"3. {example.get('sentence3', '')}")
    print(f"4. {example.get('sentence4', '')}")
    print(f"5. {example.get('sentence5', '')}\n")
```

### Sample Data

Example ROCStory:
```
1. Sarah had been dreaming of visiting Europe for years.
2. She saved up money and researched different countries.
3. Finally, she booked a trip to Italy.
4. She visited Rome, Florence, and Venice.
5. It was the best trip of her life.
```

### Key Features
- Structured 5-sentence format
- Focus on everyday scenarios
- Temporal and causal coherence
- Good for studying story structure

---

## 4. WritingPrompts Dataset

### Overview
- **Source**: https://huggingface.co/datasets/euclaise/writingprompts
- **Size**: ~300,000 prompt-story pairs
- **Format**: HuggingFace Dataset
- **Task**: Prompt-based story generation
- **Paper**: Hierarchical Neural Story Generation (Fan et al., 2018)
- **License**: Research use only
- **Description**: Stories from Reddit's WritingPrompts community, paired with creative writing prompts.

### Download Instructions

**Using HuggingFace:**

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("euclaise/writingprompts")

# Save to disk
dataset.save_to_disk("datasets/writingprompts")
```

**Alternative source:**

```python
# Alternative version with more preprocessing
dataset = load_dataset("llm-aes/writing-prompts")
```

### Loading the Dataset

```python
from datasets import load_from_disk

dataset = load_from_disk("datasets/writingprompts")

# Access prompt-story pairs
for example in dataset['train'].select(range(3)):
    print(f"Prompt: {example['prompt']}")
    print(f"Story: {example['story'][:200]}...")  # First 200 chars
    print()
```

### Sample Data

Example prompt-story pair:
```
Prompt: [WP] You are a detective investigating a series of impossible crimes.

Story: Detective Martinez stared at the locked room, completely sealed from the inside. No windows, no secret passages, and yet the victim was found with a knife in their back. This was the third "impossible" case this month, and Martinez was beginning to suspect something far stranger than any criminal mastermind...
```

### Key Features
- Creative writing prompts with full stories
- Longer form content (100-1000+ words)
- Diverse genres and styles
- Good for controllable generation research

---

## Dataset Comparison & Recommendations

### For Story Decomposition Research:
1. **Primary**: SimpleStories (has explicit annotations for components like theme, topic, style)
2. **Secondary**: ROCStories (structured 5-sentence format good for analyzing plot structure)

### For Synthetic Data Generation:
1. **Primary**: TinyStories (benchmark for synthetic story generation with LLMs)
2. **Secondary**: SimpleStories (demonstrates parameterized generation approach)

### For Controllability Research:
1. **Primary**: WritingPrompts (prompt-conditioned generation)
2. **Secondary**: SimpleStories (parameterized generation with style/theme control)

### For Benchmarking:
- Use **ROCStories** for quick evaluation (structured format, smaller size)
- Use **WritingPrompts** for realistic creative writing scenarios

---

## Combined Dataset Download Script

For convenience, here's a script to download all recommended datasets:

```python
#!/usr/bin/env python3
"""
Download all story generation datasets for Instruct-StoryMix research
"""

from datasets import load_dataset
import os

def download_all_datasets():
    datasets_to_download = {
        "tinystories": "roneneldan/TinyStories",
        "simplestories": "SimpleStories/SimpleStories",
        "rocstories": "Ximing/ROCStories",
        "writingprompts": "euclaise/writingprompts"
    }

    for name, dataset_id in datasets_to_download.items():
        print(f"\n{'='*60}")
        print(f"Downloading {name}...")
        print(f"{'='*60}")

        try:
            dataset = load_dataset(dataset_id)
            save_path = f"datasets/{name}"
            dataset.save_to_disk(save_path)
            print(f"✓ Successfully downloaded and saved to {save_path}")

            # Print dataset info
            print(f"  Splits: {list(dataset.keys())}")
            for split_name, split_data in dataset.items():
                print(f"  {split_name}: {len(split_data)} examples")

        except Exception as e:
            print(f"✗ Error downloading {name}: {e}")
            continue

    print(f"\n{'='*60}")
    print("Download complete!")
    print(f"{'='*60}")

if __name__ == "__main__":
    download_all_datasets()
```

Save this as `datasets/download_all.py` and run with:
```bash
python datasets/download_all.py
```

---

## Storage Requirements

Approximate disk space needed:

- TinyStories: ~2.5 GB
- SimpleStories: ~3.0 GB
- ROCStories: ~50 MB
- WritingPrompts: ~1.5 GB

**Total: ~7 GB**

Ensure you have sufficient disk space before downloading.

---

## Notes

- All datasets are excluded from git via `.gitignore`
- Datasets must be downloaded locally on each machine
- For reproducibility, note which dataset version/snapshot you use
- Consider using a subset for initial experiments (use `.select()` or `.shard()`)
- Some datasets require accepting license terms on HuggingFace

## Troubleshooting

**Issue**: "Dataset not found" error
**Solution**: Ensure you have accepted any license agreements on the HuggingFace dataset page

**Issue**: Download is very slow
**Solution**: Use `huggingface-cli` with `--resume-download` flag to resume interrupted downloads

**Issue**: Out of disk space
**Solution**: Download datasets one at a time, or use streaming mode: `load_dataset(..., streaming=True)`

**Issue**: Authentication required
**Solution**: Login to HuggingFace: `huggingface-cli login`
