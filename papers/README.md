# Downloaded Papers

This directory contains research papers relevant to the Instruct-StoryMix project on story decomposition, synthetic data generation, and controllable story generation with LLMs.

## Papers List

### 1. Can LLMs Generate Good Stories? Insights and Challenges from a Narrative Planning Perspective
- **File**: [2506.10161_narrative_planning_perspective.pdf](2506.10161_narrative_planning_perspective.pdf)
- **Authors**: Various
- **Year**: 2025
- **arXiv**: https://arxiv.org/abs/2506.10161
- **Why relevant**: Analyzes LLM capabilities for story generation from narrative planning perspective, discusses decomposition of stories into plot structures, causal soundness, and character intentionality. Directly addresses the hypothesis that LLMs have current limitations in story writing.

### 2. StoryVerse: Towards Co-authoring Dynamic Plot with LLM-based Character Simulation
- **File**: [2405.13042_storyverse.pdf](2405.13042_storyverse.pdf)
- **Authors**: Wang et al.
- **Year**: 2024
- **arXiv**: https://arxiv.org/abs/2405.13042
- **Why relevant**: Demonstrates story decomposition into abstract acts and character simulation. Uses narrative planning to mediate between authorial intent and emergent character behaviors. Highly relevant for component-based story generation approach.

### 3. Synthetic Data Generation Using Large Language Models: Advances in Text and Code
- **File**: [2503.14023_synthetic_data_llm.pdf](2503.14023_synthetic_data_llm.pdf)
- **Authors**: Various
- **Year**: 2025
- **arXiv**: https://arxiv.org/abs/2503.14023
- **Why relevant**: Comprehensive survey on using LLMs for synthetic data generation. Discusses bias concerns, quality control, and best practices for generating training data with LLMs - directly applicable to synthetic story data generation.

### 4. On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey
- **File**: [2406.15126_synthetic_data_survey.pdf](2406.15126_synthetic_data_survey.pdf)
- **Authors**: Various
- **Year**: 2024
- **arXiv**: https://arxiv.org/abs/2406.15126
- **Why relevant**: Survey covering data-centric solutions with LLMs, including techniques for enhancing diversity in generated data (e.g., creative randomness in prompts). Provides frameworks for evaluating synthetic data quality.

### 5. DataDreamer: A Tool for Synthetic Data Generation and Reproducible LLM Workflows
- **File**: [2402.10379_datadreamer.pdf](2402.10379_datadreamer.pdf)
- **Authors**: Various
- **Year**: 2024
- **arXiv**: https://arxiv.org/abs/2402.10379
- **Why relevant**: Provides a practical toolkit for implementing synthetic data generation workflows with LLMs while adhering to reproducibility best practices. Could be useful for implementation.

### 6. Controllable Neural Story Plot Generation via Reward Shaping
- **File**: [1809.10736_controllable_plot_generation.pdf](1809.10736_controllable_plot_generation.pdf)
- **Authors**: Tambwekar, Dhuliawala, et al.
- **Year**: 2019
- **arXiv**: https://arxiv.org/abs/1809.10736
- **Why relevant**: Foundational work on controllable story generation using reward shaping. Demonstrates how to guide language models toward specific story goals - relevant for improving controllability in story generation.

### 7. Guiding and Diversifying LLM-Based Story Generation via Answer Set Programming
- **File**: [2406.00554_asp_story_generation.pdf](2406.00554_asp_story_generation.pdf)
- **Authors**: Various
- **Year**: 2024
- **arXiv**: https://arxiv.org/abs/2406.00554
- **Why relevant**: Uses symbolic specifications (ASP) to guide LLM story generation with higher-level structure. Represents a hybrid neuro-symbolic approach to controllable generation that could complement decomposition-based approaches.

### 8. Parameterized Synthetic Text Generation with SimpleStories
- **File**: [2504.09184_simplestories.pdf](2504.09184_simplestories.pdf)
- **Authors**: Various
- **Year**: 2025
- **arXiv**: https://arxiv.org/abs/2504.09184
- **Why relevant**: Presents a synthetic story dataset generated using LLMs with parameterized prompts (topic, theme, style, narrative features). Demonstrates practical approach to decomposing story components and generating diverse synthetic data.

## Key Themes Across Papers

1. **Story Decomposition**: Papers explore various decomposition approaches including plot points (StoryVerse), abstract acts, character networks, and narrative structure components.

2. **Controllability**: Multiple approaches for controlling story generation including reward shaping, symbolic constraints (ASP), narrative planning, and parameterized prompts.

3. **Synthetic Data**: Growing body of work on using LLMs to generate high-quality synthetic training data with techniques for ensuring diversity and quality.

4. **LLM Limitations**: Consensus that current LLMs struggle with long-term coherence, satisfying story arcs, and character intentionality - motivating need for structured/decomposition-based approaches.

5. **Hybrid Approaches**: Trend toward combining symbolic planning/constraints with neural generation to get benefits of both paradigms.
