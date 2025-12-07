# Cloned Code Repositories

This directory contains relevant code repositories for story generation, synthetic data generation, and controllable generation research.

## Repository Overview

| Repository | Purpose | Key Features | Status |
|------------|---------|--------------|--------|
| datadreamer | Synthetic data generation toolkit | LLM workflows, reproducibility | Active |
| simplestories_generate | SimpleStories dataset generation | Parameterized generation | Active |
| awesome-story-generation | Paper collection/literature | Comprehensive survey | Active |
| storyplot-rewardshaping | Controllable plot generation baseline | Reward shaping | Research |
| outline2story | Event-based story generation | Cascaded events | Research |

---

## 1. DataDreamer

**Location**: `code/datadreamer/`
**URL**: https://github.com/datadreamer-dev/DataDreamer
**Paper**: https://arxiv.org/abs/2402.10379
**License**: MIT

### Purpose
Python library for synthetic data generation and reproducible LLM workflows. Essential for implementing systematic synthetic data generation pipelines.

### Key Features
- Prompt engineering and data generation
- Multi-model support (OpenAI, HuggingFace, Anthropic, etc.)
- Automatic caching and resumability
- Multi-GPU training and inference
- Reproducibility features (logging, versioning)
- Dataset and model publishing utilities

### Installation

```bash
cd code/datadreamer
pip install -e .
```

Or install from PyPI:
```bash
pip install datadreamer
```

### Quick Start

```python
from datadreamer import DataDreamer
from datadreamer.llms import OpenAI
from datadreamer.steps import Prompt

with DataDreamer("./output"):
    # Use GPT-4 to generate stories
    llm = OpenAI(model_name="gpt-4")

    # Generate synthetic stories
    generated = Prompt(
        "Generate a short story about [TOPIC]",
        llm=llm,
        inputs={"TOPIC": ["adventure", "mystery", "romance"]},
        outputs={"story": "str"}
    )
```

### Documentation
- Full docs: https://datadreamer.dev
- Examples: `code/datadreamer/examples/`

### Relevance to Project
Highly relevant for implementing systematic synthetic data generation workflows. Provides infrastructure for reproducible experiments with synthetic story data.

---

## 2. SimpleStories Generation Code

**Location**: `code/simplestories_generate/`
**URL**: https://github.com/simple-stories/simple_stories_generate
**Paper**: https://arxiv.org/abs/2504.09184
**License**: Apache 2.0

### Purpose
Dataset generation code for creating the SimpleStories dataset using parameterized prompts and OpenAI's Batch API.

### Key Features
- Parameterized prompt generation (theme, topic, style, narrative features)
- Cost-effective batch generation with OpenAI API
- Quality control and filtering
- Multi-language support (English, Japanese)
- Story annotation and metadata

### Key Files
- `generate_stories.py` - Main generation script
- `prompts/` - Prompt templates for different story types
- `utils/` - Helper functions for API calls and data processing

### Usage Example

```python
# Generate stories with specific parameters
python generate_stories.py \
    --theme "adventure" \
    --topic "forest exploration" \
    --style "descriptive" \
    --num_stories 1000 \
    --output stories.jsonl
```

### Relevance to Project
**Extremely relevant**: Demonstrates practical implementation of story decomposition (into theme, topic, style) and synthetic generation. Can serve as a baseline approach for the research hypothesis.

---

## 3. Awesome Story Generation

**Location**: `code/awesome-story-generation/`
**URL**: https://github.com/yingpengma/Awesome-Story-Generation
**License**: N/A (Collection)

### Purpose
Comprehensive collection of papers and resources about story generation in the LLM era. Excellent reference for literature review.

### Contents
- Curated list of papers on story generation
- Categorized by approach (LLM-based, controllable, evaluation, etc.)
- Links to papers, code, and datasets
- Regular updates with new publications

### Categories Covered
- LLM-based Story Generation
- Controllable Generation
- Long-form Narrative
- Evaluation Metrics
- Datasets
- Character and Plot Modeling

### Relevance to Project
Useful for identifying additional relevant papers and staying current with the field. Good for finding related work and baselines.

---

## 4. StoryPlot-RewardShaping

**Location**: `code/storyplot-rewardshaping/`
**URL**: https://github.com/lara-martin/StoryPlot-RewardShaping
**Paper**: https://arxiv.org/abs/1809.10736 (IJCAI 2019)
**License**: Research code

### Purpose
Implementation of controllable neural story plot generation using reward shaping. Classic baseline for controllable generation.

### Key Features
- Reward-based guidance for plot generation
- Tracks story progression toward goals
- Language model fine-tuning with reinforcement learning
- Evaluation metrics for plot coherence

### Key Files
- `train.py` - Training script with reward shaping
- `generate.py` - Story generation with trained models
- `rewards/` - Reward function implementations
- `models/` - Neural model architectures

### Setup

```bash
cd code/storyplot-rewardshaping
pip install -r requirements.txt

# Train model with reward shaping
python train.py --config configs/default.yaml
```

### Relevance to Project
**Important baseline**: Demonstrates how to add controllability to story generation through reward signals. Could be compared against decomposition-based approaches for controllability.

### Notes
- Code is from 2019, may need updates for modern PyTorch
- Requires ROCStories dataset for training
- GPU recommended for training

---

## 5. Outline2Story

**Location**: `code/outline2story/`
**URL**: https://github.com/fangleai/Outline2Story
**Paper**: Outline to Story: Fine-grained Controllable Story Generation
**License**: Research code

### Purpose
Generates stories from event outlines in a cascaded manner. Demonstrates controllable generation via plot structure.

### Key Features
- Event-based story planning
- Cascaded generation (outline → events → story)
- Fine-grained control over plot points
- Training and evaluation scripts

### Key Components
- **Event Planner**: Generates event sequences from high-level outline
- **Story Generator**: Expands events into full narrative
- **Evaluation**: Metrics for coherence and faithfulness to outline

### Key Files
- `train_planner.py` - Train event planning model
- `train_generator.py` - Train story generation model
- `generate.py` - End-to-end generation pipeline
- `evaluate.py` - Evaluation metrics

### Usage

```bash
cd code/outline2story

# Train models
python train_planner.py --data_dir ../datasets/writingprompts
python train_generator.py --data_dir ../datasets/writingprompts

# Generate stories from outline
python generate.py --outline "Hero discovers secret. Villain threatens city. Hero saves day."
```

### Relevance to Project
**Highly relevant**: Demonstrates story decomposition into events/outline structure. Shows how decomposition can enable better controllability. Good baseline for comparing decomposition approaches.

---

## Installation Summary

To set up all repositories for experimentation:

```bash
# DataDreamer (most important for synthetic data generation)
cd code/datadreamer && pip install -e . && cd ../..

# SimpleStories generation (requires OpenAI API key)
cd code/simplestories_generate && pip install -r requirements.txt && cd ../..

# StoryPlot-RewardShaping (baseline)
cd code/storyplot-rewardshaping && pip install -r requirements.txt && cd ../..

# Outline2Story (baseline)
cd code/outline2story && pip install -r requirements.txt && cd ../..
```

**Note**: Some repositories may have conflicting dependencies. Consider using separate virtual environments for each.

---

## Recommended Usage for Instruct-StoryMix Project

### 1. For Synthetic Data Generation
- **Primary**: Use DataDreamer framework for reproducible synthetic data workflows
- **Reference**: Study SimpleStories generation code for parameterized approaches

### 2. For Story Decomposition
- **Study**: Outline2Story's event-based decomposition approach
- **Adapt**: SimpleStories' parameterization (theme, topic, style, narrative features)
- **Novel**: Develop your own decomposition scheme based on research hypothesis

### 3. For Controllability Baselines
- **Baseline 1**: StoryPlot-RewardShaping (reward-based control)
- **Baseline 2**: Outline2Story (structure-based control)
- **Compare**: Your decomposition-based approach against these

### 4. For Literature Review
- **Reference**: Awesome-Story-Generation for staying current with papers
- **Identify**: Additional baselines and evaluation approaches

---

## Common Dependencies

Most repositories require:
- Python 3.7+
- PyTorch 1.8+
- Transformers (HuggingFace)
- datasets (HuggingFace)
- numpy, pandas
- OpenAI API (for SimpleStories)

Create a project environment:

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Install common dependencies
pip install torch transformers datasets
pip install openai anthropic  # For LLM APIs
pip install pandas numpy scikit-learn
pip install jupyter notebook  # For experimentation
```

---

## Troubleshooting

### Issue: Import errors or missing dependencies
**Solution**: Each repository may need its own virtual environment. Use:
```bash
python -m venv repo_venv
source repo_venv/bin/activate
pip install -r requirements.txt
```

### Issue: CUDA/GPU errors
**Solution**: Check PyTorch CUDA compatibility:
```bash
python -c "import torch; print(torch.cuda.is_available())"
```

### Issue: API key errors (OpenAI, Anthropic)
**Solution**: Set environment variables:
```bash
export OPENAI_API_KEY="your-key-here"
export ANTHROPIC_API_KEY="your-key-here"
```

### Issue: Old code not compatible with new libraries
**Solution**: Check requirements.txt for pinned versions, or update code for modern APIs

---

## Next Steps

1. **Set up DataDreamer** - Most important for implementing synthetic data workflows
2. **Study SimpleStories generation** - Learn parameterized generation approach
3. **Review baseline approaches** - Understand existing controllable generation methods
4. **Identify gaps** - What do existing approaches not address that your hypothesis tackles?
5. **Plan experiments** - Design experiments comparing your approach to baselines

---

## Additional Resources to Consider

Based on the literature, you may also want to explore:

- **TinyStories generation code**: Check if available for comparison with SimpleStories
- **Narrative planning systems**: PDDL-based planners for story generation
- **Evaluation frameworks**: Automatic metrics for story quality and coherence
- **Character modeling**: Systems for consistent character behavior

These can be added to the repository as the project progresses.
