# Instruct-StoryMix: LLM-Based Story Decomposition and Synthetic Data Generation

**Research investigating whether LLMs can decompose stories into components and generate controllable synthetic narratives**

---

## Overview

This research explores whether the Instruct-SkillMix paradigm (decompose tasks → recombine skills → generate synthetic data) can be applied to creative writing. We investigate:

1. Can LLMs extract meaningful **story components** (theme, genre, plot events, character traits, style)?
2. Can we generate **synthetic stories** by recombining these components?
3. Does this improve **controllability** compared to baseline prompting approaches?

**Spoiler**: ✅ Decomposition and recombination work, but ⚠️ modern LLMs are already very controllable even without decomposition (all methods achieved 100% constraint satisfaction on simple tests).

---

## Key Findings

### What We Learned

✅ **Component extraction is reliable**
- 100% success rate extracting 5 components from 5 stories
- Components are semantically meaningful and well-structured

✅ **Recombination generates coherent stories**
- Created 10 synthetic stories by randomly mixing components
- All outputs were fluent, coherent, and incorporated specified elements

⚠️ **All methods show excellent controllability**
- Component-based: 100% constraint satisfaction
- Zero-shot baseline: 100% constraint satisfaction
- Simple parameterized: 100% constraint satisfaction
- → Modern LLMs are already very good at following specifications!

📊 **Quality is comparable, with slight advantages**
- Component-based stories: 132 words average (+16% vs zero-shot)
- Larger vocabulary: 361 unique words (+14% vs zero-shot)
- Similar lexical diversity across all methods

### Practical Takeaways

**When to use component-based approach:**
- Generating large-scale synthetic training data (systematic recombination)
- Needing fine-grained control over story structure (plot events, character arcs)
- Creating metadata-rich datasets (theme/genre/style annotations)
- Interpretability matters (transparent generation process)

**When baselines suffice:**
- Simple, well-specified story generation tasks
- Quick prototyping (fewer prompt components = faster)
- Cost-sensitive applications (shorter prompts = lower API costs)

---

## Quick Start

### Setup

```bash
# Create isolated environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install openai numpy matplotlib seaborn pandas jupyterlab

# Set API key
export OPENAI_API_KEY="your-key-here"
```

### Run Experiments

```bash
# Open the research notebook
jupyter lab notebooks/2025-12-07-18-42_StoryDecomposition.ipynb
```

Or run the pipeline programmatically:

```python
from openai import OpenAI
import json

client = OpenAI()

# 1. Extract components from a story
def extract_components(story_text):
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{
            "role": "user",
            "content": f"""Extract story components in JSON:
            1. theme (1-2 sentences)
            2. genre (1-2 words)
            3. plot_events (3-5 key beats)
            4. character_profile (1-2 sentences)
            5. style (1-3 words)

            Story: {story_text}"""
        }],
        temperature=0
    )
    return json.loads(response.choices[0].message.content)

# 2. Generate story from components
def generate_story(theme, genre, events, character, style):
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{
            "role": "user",
            "content": f"""Write a short story with:
            - Theme: {theme}
            - Genre: {genre}
            - Plot Events: {events}
            - Character: {character}
            - Style: {style}"""
        }],
        temperature=0.7
    )
    return response.choices[0].message.content

# Example usage
story = "Sarah saved money for years and finally traveled to Italy..."
components = extract_components(story)
new_story = generate_story(**components)
```

---

## Project Structure

```
instruct-story-mix-ad41/
├── README.md                   # This file
├── REPORT.md                   # Comprehensive research report
├── planning.md                 # Original research plan
├── literature_review.md        # Background and related work
├── resources.md                # Dataset and code resources catalog
│
├── notebooks/                  # Jupyter notebooks
│   └── 2025-12-07-18-42_StoryDecomposition.ipynb
│
├── results/                    # Experimental outputs
│   ├── extracted_components.json
│   ├── controllability_experiment.json
│   ├── comprehensive_results.json
│   ├── quality_metrics_comparison.png
│   └── synthetic_dataset_analysis.png
│
├── papers/                     # Downloaded research papers
├── datasets/                   # Story datasets (not in git)
├── code/                       # Baseline implementations
│
├── requirements.txt            # Python dependencies
└── pyproject.toml             # Project metadata
```

---

## Results Summary

### Controllability Performance

| Method | Constraint Satisfaction | Avg Length | Vocabulary Size |
|--------|------------------------|------------|-----------------|
| Component-Based | **100%** | 132 words | 361 words |
| Zero-Shot | **100%** | 114 words | 317 words |
| Simple Parameterized | **100%** | 123 words | 344 words |

### Sample Synthetic Story

**Recombined Components:**
- Theme: "Overcoming fears leads to personal growth"
- Genre: "mystery"
- Style: "descriptive"

**Generated Output:**
> Under the haunting shadows of the old oak tree, Maya stood frozen, paralyzed by the whispers of her childhood fears—a fear of heights that had kept her earthbound for far too long. With a deep breath that tasted of courage, she stepped forward, determined to conquer the towering rock wall before her, each grip and foothold a heartbeat of defiance against the doubt that clung to her like ivy...

*(Full story: 155 words, coherently combining mystery + overcoming fears + descriptive style)*

---

## Methodology

### Approach

**Three-phase experimental design:**

1. **Component Extraction** → Use LLM to decompose existing stories into 5 components
2. **Synthetic Generation** → Randomly recombine components to create novel stories
3. **Controllability Evaluation** → Compare component-based vs baseline approaches

### Components Extracted

1. **Theme**: High-level message (e.g., "perseverance leads to success")
2. **Genre**: Story domain (e.g., "mystery", "slice of life")
3. **Plot Events**: 3-5 key story beats in sequence
4. **Character Profile**: Main character traits and motivations
5. **Style**: Writing characteristics (e.g., "descriptive", "dialogue-heavy")

### Baselines Compared

- **Zero-Shot**: Direct prompting ("Write a story about X")
- **Few-Shot**: Provide example stories, then prompt
- **Simple Parameterized**: Specify theme + genre + style only (fewer components than our approach)

### Evaluation Metrics

- **Constraint Satisfaction**: Do generated stories contain specified components? (LLM-as-judge)
- **Vocabulary Size**: Unique words (diversity indicator)
- **Unique Word Ratio**: Lexical diversity measure
- **Story Length**: Average words per story

---

## Limitations

1. **Small sample size**: 5 original stories, 10 synthetic, 5 test cases
2. **Simple test cases**: All methods achieved perfect scores (ceiling effect)
3. **Short stories only**: Tested 5-sentence format (~100-200 words)
4. **No human evaluation**: Relied on LLM-as-judge (potential bias)
5. **Single model**: Used GPT-4o-mini only (cheaper but lower quality than GPT-4)

---

## Future Work

### Immediate Next Steps

1. **Harder test cases**: Complex plots, ambiguous themes, contradictory components
2. **Human evaluation**: Validate LLM-as-judge with human raters
3. **Long-form generation**: Test on 1000+ word narratives where decomposition may help more
4. **Downstream training**: Fine-tune model on synthetic data, evaluate quality

### Broader Extensions

- Apply to other creative tasks (poetry, dialogue, screenplays)
- Test on non-English stories
- Interactive storytelling (components as player choices)
- Educational applications (generate practice stories with specific learning objectives)

---

## Citation

If you use this work, please cite:

```
@misc{instructstorymix2025,
  title={Instruct-StoryMix: LLM-Based Story Decomposition and Synthetic Data Generation},
  author={Research Study},
  year={2025},
  note={Investigating component-based controllable story generation}
}
```

---

## Related Work

- **Instruct-SkillMix** (arXiv:2408.14774): Task decomposition for instruction tuning
- **SimpleStories** (arXiv:2504.09184): Parameterized synthetic story generation
- **TinyStories** (arXiv:2305.07759): Synthetic story generation for small LMs
- **StoryVerse** (arXiv:2405.13042): Character-based story decomposition
- **Outline2Story**: Event-based cascaded story generation

See `literature_review.md` for comprehensive related work analysis.

---

## License

This research code is provided for educational and research purposes.

---

## Contact

For questions or collaboration:
- See `REPORT.md` for detailed findings
- See `planning.md` for methodology
- See Jupyter notebook for implementation details

**Research completed**: December 7, 2025
**Total research time**: ~6 hours
**Total cost**: ~$2-3 (using GPT-4o-mini)
