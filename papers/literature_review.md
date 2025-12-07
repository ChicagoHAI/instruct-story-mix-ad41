# Literature Review: Instruct-StoryMix

## Research Hypothesis
Large language models can be used to decompose stories into components, generate synthetic data from these components, and improve controllability in story generation, despite current limitations in LLM story writing ability.

---

## Executive Summary

This literature review examines recent research (2019-2025) on story generation with LLMs, with emphasis on:
1. **Story decomposition** - Breaking stories into manageable components
2. **Synthetic data generation** - Using LLMs to create training data
3. **Controllable generation** - Guiding story creation toward specific goals

**Key Finding**: Current LLMs excel at short-term coherence but struggle with long-term narrative structure. Decomposition-based approaches (breaking stories into components like plot points, themes, characters, events) show promise for improving both controllability and quality.

**Recommendation**: The hypothesis is well-grounded in existing research. Multiple papers demonstrate that decomposing stories into components (events, themes, character actions) improves controllability. The next frontier is systematically generating synthetic training data from these components.

---

## 1. Research Area Overview

### 1.1 The Challenge of LLM Story Generation

Modern LLMs (GPT-4, Claude, etc.) can generate locally coherent text but face challenges with:
- **Long-term coherence**: Maintaining plot threads over long narratives
- **Character consistency**: Keeping character behaviors and personalities stable
- **Narrative arc**: Creating satisfying beginning-middle-end structure
- **Goal-directed generation**: Writing toward specific outcomes

### 1.2 Why Story Decomposition Matters

Story decomposition addresses these limitations by:
1. Breaking complex narrative generation into manageable sub-problems
2. Enabling explicit control over story components
3. Providing structure that LLMs can follow
4. Creating intermediate representations suitable for synthetic data generation

### 1.3 Research Landscape

The field has evolved through three waves:
1. **Pre-LLM era (pre-2020)**: Symbolic planning, template-based systems
2. **Early LLM era (2020-2023)**: Fine-tuning, prompt engineering, reward shaping
3. **Modern LLM era (2024-2025)**: Hybrid systems, decomposition, synthetic data

---

## 2. Key Papers Analysis

### 2.1 Story Generation with LLMs: Capabilities and Limitations

#### Paper: "Can LLMs Generate Good Stories? Insights and Challenges from a Narrative Planning Perspective"
- **Citation**: arXiv:2506.10161 (2025)
- **Key Contribution**: Systematic evaluation of LLM story generation through narrative planning lens

**Key Findings**:
- GPT-4 tier LLMs can generate **causally sound** stories at small scales
- Struggle with **character intentionality** - understanding why characters do things
- Fail to produce satisfying **overall story arcs** in longer narratives
- Best at generating individual scenes, worst at long-term planning

**Relevance to Hypothesis**:
✓ Confirms LLM limitations in story writing
✓ Suggests decomposition into "scenes" or "plot points" as promising approach
✓ Highlights need for explicit character intentionality modeling

**Methodology Insights**:
- Evaluated stories on: causal soundness, intentionality, dramatic conflict
- Used structured benchmarks for systematic assessment
- Compared symbolic planners vs. pure LLM generation

---

### 2.2 Decomposition-Based Approaches

#### Paper: "StoryVerse: Towards Co-authoring Dynamic Plot with LLM-based Character Simulation"
- **Citation**: arXiv:2405.13042 (Wang et al., 2024)
- **Code**: Not publicly available (Autodesk Research)

**Key Innovation**: **Abstract Acts** - high-level plot points that mediate between:
- Author's intended plot structure
- LLM-simulated character behaviors
- Emergent narrative from character interactions

**Decomposition Approach**:
```
Story = Abstract Acts → Character Actions → Narrative Events
```

**Components**:
1. **Abstract Acts**: Writer-defined plot milestones (e.g., "Hero discovers secret")
2. **Character Simulator**: LLM generates character actions based on personality/goals
3. **Narrative Planner**: Sequences actions to satisfy abstract acts while respecting character consistency

**Key Findings**:
- Decomposition into abstract acts improves **authorial control**
- Character simulation adds **emergent richness** not possible with pure planning
- Hybrid approach balances **controllability** and **creativity**

**Relevance to Hypothesis**:
✓ Demonstrates successful story decomposition approach
✓ Shows how components (acts, character actions) improve controllability
✓ Provides framework for thinking about decomposition levels

**Limitations**:
- Prototype system, not fully evaluated
- Requires manual definition of abstract acts
- No systematic synthetic data generation

---

#### Paper: "Outline2Story: Fine-grained Controllable Story Generation from Cascaded Events"
- **Citation**: Fang et al.
- **Code**: https://github.com/fangleai/Outline2Story

**Key Innovation**: Cascaded generation with event outlines

**Decomposition Approach**:
```
Outline → Event Sequence → Story
```

**Methodology**:
1. High-level outline (user-provided)
2. Event planner generates detailed event sequence
3. Story generator expands events into narrative

**Key Findings**:
- Event-based decomposition improves **plot coherence**
- Cascaded approach allows control at multiple granularities
- Training separate models for planning and generation is effective

**Relevance to Hypothesis**:
✓ Validates event-based decomposition
✓ Shows cascaded generation improves controllability
✓ Provides baseline for comparison

---

### 2.3 Synthetic Data Generation with LLMs

#### Paper: "Parameterized Synthetic Text Generation with SimpleStories"
- **Citation**: arXiv:2504.09184 (Finke et al., 2025)
- **Dataset**: https://huggingface.co/datasets/SimpleStories/SimpleStories
- **Code**: https://github.com/simple-stories/simple_stories_generate

**Key Innovation**: Parameterized prompts for diverse synthetic story generation

**Decomposition Components**:
- **Theme**: Overarching message (adventure, friendship, courage)
- **Topic**: Subject matter (forest, school, space)
- **Style**: Writing style (descriptive, dialogue-heavy, simple)
- **Narrative Feature**: Structural element (first-person, twist ending, moral)

**Generation Method**:
```python
prompt = f"Write a story with:
  Theme: {theme}
  Topic: {topic}
  Style: {style}
  Feature: {narrative_feature}
  Words to include: {random_words}"
```

**Key Findings**:
- Parameterization creates **higher diversity** than simple prompting
- Random word injection increases **creative variation**
- Generated 2M+ high-quality stories for training small LMs
- **Semantic and syntactic diversity** both improved

**Relevance to Hypothesis**:
✓ **Directly supports hypothesis** - demonstrates LLM-based synthetic story generation
✓ Shows decomposition into components (theme/topic/style) works well
✓ Provides concrete methodology for synthetic data generation
✓ Proves synthetic data quality sufficient for training effective models

**Methodology We Can Adopt**:
- Parameterized prompt templates
- Batch generation with OpenAI API
- Quality filtering and validation
- Metadata preservation for analysis

---

#### Paper: "On LLMs-Driven Synthetic Data Generation, Curation, and Evaluation: A Survey"
- **Citation**: arXiv:2406.15126 (2024)

**Key Insights on Synthetic Data**:

**Quality Factors**:
1. **Diversity**: Critical for preventing model collapse
   - Use creative randomness (random words, varied prompts)
   - Temperature sampling
   - Multiple generation rounds with different seeds

2. **Bias Concerns**: LLMs inherit biases (e.g., gender stereotypes in character generation)
   - Monitor demographic distributions
   - Explicit debiasing in prompts
   - Post-generation filtering

3. **Quality vs. Quantity**: Smaller high-quality > larger low-quality
   - Filter outputs by perplexity, coherence scores
   - Use LLM-as-judge for quality assessment

**Best Practices**:
- **Prompt engineering**: Detailed specifications reduce quality variance
- **Multi-stage generation**: Generate outline, then details
- **Self-correction**: LLM critiques and refines own outputs
- **Ensemble approaches**: Multiple models for robustness

**Relevance to Hypothesis**:
✓ Provides framework for evaluating synthetic story data quality
✓ Identifies key challenges (diversity, bias) to address
✓ Suggests concrete techniques for improvement

---

#### Paper: "DataDreamer: A Tool for Synthetic Data Generation and Reproducible LLM Workflows"
- **Citation**: arXiv:2402.10379 (Patel et al., 2024)
- **Code**: https://github.com/datadreamer-dev/DataDreamer

**Key Contribution**: Practical toolkit for reproducible synthetic data workflows

**Features Relevant to Our Research**:
1. **Standardized interfaces** for multiple LLM providers
2. **Automatic caching** - avoid re-generating expensive data
3. **Resumability** - continue interrupted generation runs
4. **Versioning and logging** - track data provenance
5. **Multi-GPU support** - scale generation efficiently

**Example Workflow**:
```python
with DataDreamer("story_generation"):
    # Define components
    themes = ["adventure", "mystery", "friendship"]
    styles = ["descriptive", "dialogue-heavy", "suspenseful"]

    # Generate synthetic stories
    stories = Prompt(
        "Generate story with theme={theme}, style={style}",
        llm=GPT4(),
        inputs={"theme": themes, "style": styles}
    )

    # Filter and curate
    quality_stories = Filter(
        stories,
        filter_fn=lambda x: quality_score(x) > 0.7
    )
```

**Relevance to Hypothesis**:
✓ Provides implementation framework for hypothesis testing
✓ Ensures reproducibility - critical for research validity
✓ Handles practical concerns (cost, failures, caching)

---

### 2.4 Controllable Story Generation

#### Paper: "Controllable Neural Story Plot Generation via Reward Shaping"
- **Citation**: arXiv:1809.10736 (Tambwekar et al., IJCAI 2019)
- **Code**: https://github.com/lara-martin/StoryPlot-RewardShaping

**Key Innovation**: Reward-based guidance for plot progression

**Approach**:
1. Define **plot goals** (e.g., "character learns lesson", "villain defeated")
2. Train **reward model** to recognize progress toward goals
3. **Fine-tune LM** using reinforcement learning with rewards
4. Generate stories that naturally progress toward goals

**Key Findings**:
- Reward shaping significantly improves **goal attainment**
- Stories maintain coherence while achieving targets
- Can guide toward abstract goals (themes, emotional arcs)

**Limitations**:
- Requires expensive RL training
- Reward model design is challenging
- Pre-LLM era approach, may not scale to modern models

**Relevance to Hypothesis**:
✓ Alternative approach to controllability (compare against decomposition)
✓ Demonstrates that controllability improves story quality
✓ Useful baseline for experimental comparison

---

#### Paper: "Guiding and Diversifying LLM-Based Story Generation via Answer Set Programming"
- **Citation**: arXiv:2406.00554 (2024)

**Key Innovation**: Symbolic constraints (ASP) guide LLM generation

**Approach**:
1. Writer specifies **logical constraints** (e.g., "character X must appear in scene 2")
2. ASP solver generates **valid story structures**
3. LLM fills in narrative details respecting structure

**Advantages**:
- **Precise control** over story structure
- **Guaranteed satisfaction** of constraints
- **Diverse outputs** from multiple ASP solutions

**Key Findings**:
- Hybrid neuro-symbolic approach combines strengths
- LLM creativity + symbolic precision = better control
- Users prefer constrained generation for specific tasks

**Relevance to Hypothesis**:
✓ Another controllability approach for comparison
✓ Shows value of explicit structure (related to decomposition)
✓ Demonstrates that constraints improve user satisfaction

---

## 3. Common Methodologies Across Papers

### 3.1 Decomposition Strategies

Papers decompose stories at different levels:

| Level | Examples | Papers Using This |
|-------|----------|-------------------|
| **Narrative Arc** | Beginning/Middle/End, 3-act structure | StoryVerse (abstract acts) |
| **Plot Events** | Event sequences, plot points | Outline2Story, ASP paper |
| **Story Components** | Theme, topic, style, characters | SimpleStories |
| **Sentence Level** | Individual sentences, 5-sentence structure | ROCStories dataset |
| **Character Actions** | What characters do and why | StoryVerse character simulation |

**Insight**: Different decomposition levels serve different purposes:
- **High-level** (theme, arc): Authorial intent, overall structure
- **Mid-level** (events, plot points): Narrative coherence
- **Low-level** (sentences, actions): Local consistency

**Recommendation for Our Research**: Use **multi-level decomposition**:
1. Theme/genre (high-level intent)
2. Plot structure (mid-level events)
3. Character profiles (who acts and why)
4. Scene details (low-level content)

---

### 3.2 Generation Approaches

Common patterns:

**1. Cascaded Generation** (Outline2Story, StoryVerse)
```
High-level structure → Detailed plan → Full narrative
```
- Advantages: Clear control, interpretable intermediate steps
- Disadvantages: Error propagation, rigid structure

**2. Parameterized Prompting** (SimpleStories, TinyStories)
```
Template + Parameters → LLM → Story
```
- Advantages: Simple, scalable, diverse outputs
- Disadvantages: Less control over detailed structure

**3. Iterative Refinement** (DataDreamer patterns)
```
Generate → Critique → Revise → Repeat
```
- Advantages: Quality improvement, self-correction
- Disadvantages: Expensive (multiple LLM calls)

**4. Hybrid Neuro-Symbolic** (ASP paper)
```
Symbolic constraints + Neural generation → Controlled story
```
- Advantages: Precise control, guaranteed properties
- Disadvantages: Requires formal specification, less flexible

---

### 3.3 Evaluation Approaches

Papers evaluate on multiple dimensions:

**Automatic Metrics**:
- **Perplexity**: How natural/fluent is the text?
- **Diversity**: N-gram diversity, embedding space coverage
- **Coherence**: Sentence similarity, entity consistency
- **Goal Achievement**: Does story satisfy constraints/goals?

**Human Evaluation**:
- **Overall Quality**: Is this a good story?
- **Coherence**: Does the plot make sense?
- **Interestingness**: Is it engaging/creative?
- **Controllability**: Does it match the intent?

**Specialized Metrics for Story**:
- **Causal Soundness**: Do events logically follow?
- **Character Consistency**: Do characters stay in-character?
- **Narrative Arc**: Is there clear beginning/middle/end?
- **Emotional Progression**: Does emotional tone flow naturally?

**Recommendation**: Use **multi-faceted evaluation**:
1. Automatic metrics for scalability
2. Human evaluation for quality assessment
3. Task-specific metrics for controllability

---

## 4. Standard Baselines

Based on the literature, these are established baselines:

### 4.1 Generation Baselines

**Baseline 1: Fine-tuned Language Model**
- Fine-tune GPT-2/BART on story dataset
- Standard autoregressive generation
- **What it tests**: Can learned model generate stories?

**Baseline 2: Prompted LLM (Zero-shot)**
- Prompt GPT-4 with "Write a story about X"
- No decomposition, direct generation
- **What it tests**: Raw LLM capability

**Baseline 3: Prompted LLM (Few-shot)**
- Provide example stories in prompt
- In-context learning approach
- **What it tests**: Can examples guide generation?

### 4.2 Controllability Baselines

**Baseline 4: Reward Shaping** (StoryPlot-RewardShaping)
- RL-based control toward goals
- **What it tests**: Can RL provide control?

**Baseline 5: Event Outlines** (Outline2Story)
- Cascaded generation from events
- **What it tests**: Does event decomposition help?

**Baseline 6: Constrained Generation** (ASP approach)
- Symbolic constraints + LLM
- **What it tests**: Do formal constraints improve control?

### 4.3 Our Proposed Approach

**Approach: Multi-level Component Decomposition + Synthetic Data**
```
1. Decompose stories into: theme, plot events, character profiles, style
2. Generate synthetic training data from component combinations
3. Train/fine-tune models on synthetic data
4. Evaluate controllability and quality
```

**What it tests**: Can systematic decomposition + synthetic data improve both generation quality AND controllability?

---

## 5. Evaluation Metrics

Based on literature review, recommended metrics:

### 5.1 Generation Quality

**Fluency**:
- Perplexity (GPT-2 scorer)
- Grammar error rate

**Coherence**:
- Sentence similarity (BERT-score between adjacent sentences)
- Entity consistency (track character/location mentions)

**Diversity**:
- Self-BLEU (lower = more diverse)
- Embedding space coverage (distance between stories)

### 5.2 Controllability

**Component Adherence**:
- Theme classification accuracy (does generated story match intended theme?)
- Event sequence alignment (do plot events appear as specified?)
- Style consistency (is style maintained throughout?)

**Goal Achievement**:
- Constraint satisfaction rate (% of specifications met)
- Human judgment of control (does it match intent?)

### 5.3 Story-Specific Quality

**Narrative Structure**:
- Beginning/middle/end detection (classify sentences)
- Emotional arc progression (sentiment over time)

**Character Consistency**:
- Character action coherence (do actions match personality?)
- Dialogue consistency (voice remains consistent)

**Engagement**:
- Human ratings: interesting, engaging, creative
- Preference tests: A vs B comparisons

---

## 6. Datasets in the Literature

### 6.1 Most Commonly Used

**1. ROCStories** (100K stories)
- 5-sentence everyday stories
- Good for: quick experiments, structure analysis
- Used in: Most pre-2023 papers

**2. WritingPrompts** (300K prompt-story pairs)
- Reddit creative writing
- Good for: prompt-based generation, realistic scenarios
- Used in: Outline2Story, many controllability papers

**3. TinyStories** (2.1M synthetic stories)
- GPT-3.5/4 generated, simple vocab
- Good for: studying synthetic data, training small models
- Used in: Benchmark for synthetic data quality

**4. SimpleStories** (2M synthetic stories with annotations)
- Parameterized generation with metadata
- Good for: component-based research, controllability
- Used in: Recent decomposition/controllability work

### 6.2 Recommended for Our Research

**Primary Dataset**: SimpleStories
- Has component annotations (theme, topic, style)
- Demonstrates successful synthetic data generation
- Good size for experimentation

**Baseline Dataset**: WritingPrompts
- Real human-written stories for quality comparison
- Prompt-story pairs useful for controllability

**Evaluation Dataset**: ROCStories
- Small, standardized for quick evaluation
- Well-studied for comparison with prior work

---

## 7. Gaps and Opportunities

### 7.1 Identified Gaps

**Gap 1: Systematic Component Decomposition**
- Existing work uses ad-hoc decomposition schemes
- No systematic framework for choosing decomposition level
- **Opportunity**: Develop principled decomposition methodology

**Gap 2: Synthetic Data from Components**
- SimpleStories generates from components, but no systematic study
- Unknown: which components matter most? what combinations work best?
- **Opportunity**: Systematic exploration of component space for synthetic data

**Gap 3: Decomposition for Controllability**
- Outline2Story and StoryVerse show promise, but limited evaluation
- No comparison of decomposition-based vs. other controllability approaches
- **Opportunity**: Rigorous comparison of controllability methods

**Gap 4: Evaluation of Decomposition Approaches**
- No standard metrics for evaluating decomposition quality
- Unclear how to measure "good" decomposition
- **Opportunity**: Develop evaluation framework for decomposition

**Gap 5: Scaling to Long-form Narratives**
- Most work focuses on short stories (<1000 words)
- Long-form generation (novels, scripts) largely unexplored
- **Opportunity**: Test if decomposition helps at scale

### 7.2 Where Our Hypothesis Fits

**Research Hypothesis**: LLMs can decompose stories → generate synthetic data → improve controllability

**Novel Contributions**:
1. **Systematic decomposition framework**: Principled approach to choosing components
2. **Synthetic data from decomposition**: Generate training data by recombining components
3. **Controllability through decomposition**: Use components as control knobs
4. **Evaluation framework**: Metrics for assessing decomposition quality

**Why This Matters**:
- Addresses all 4 identified gaps
- Combines insights from synthetic data + controllability literature
- Practical: provides concrete methodology for better story generation

---

## 8. Recommendations for Experimental Design

### 8.1 Research Questions

**RQ1: Decomposition**
- What components should stories be decomposed into?
- At what granularity (high-level vs. detailed)?
- How to extract components from existing stories?

**RQ2: Synthetic Data Generation**
- Can we generate quality synthetic data by recombining components?
- What component combinations produce diverse, coherent stories?
- How much synthetic data is needed for downstream tasks?

**RQ3: Controllability**
- Does component-based generation improve controllability vs. baselines?
- Which components provide most effective control?
- Trade-off between control and creative quality?

**RQ4: Overall Quality**
- Do models trained on component-based synthetic data generate better stories?
- Compared to: real data, non-decomposed synthetic data, baseline models?

### 8.2 Recommended Experiments

**Experiment 1: Component Extraction**
```
Input: Existing stories (ROCStories, WritingPrompts)
Method: Use GPT-4 to extract components (theme, events, characters, style)
Evaluation: Human validation of extracted components
Outcome: Component extraction methodology + quality assessment
```

**Experiment 2: Synthetic Data Generation**
```
Input: Extracted components
Method: Generate stories by sampling component combinations
Evaluation: Quality (perplexity, human ratings), diversity (self-BLEU)
Outcome: Synthetic dataset + quality analysis
```

**Experiment 3: Controllability Comparison**
```
Input: Test prompts with desired components
Methods:
  - Baseline 1: Direct LLM prompting
  - Baseline 2: Event outlines (Outline2Story)
  - Baseline 3: Reward shaping
  - Our approach: Component-based generation
Evaluation: Constraint satisfaction, human preference, quality metrics
Outcome: Controllability comparison + analysis
```

**Experiment 4: Downstream Task Performance**
```
Input: Synthetic vs. real data
Method: Train story generation models on each
Evaluation: Generation quality on held-out test set
Outcome: Assessment of synthetic data value
```

### 8.3 Recommended Baselines

**Must Compare Against**:
1. **GPT-4 zero-shot** - Raw LLM capability
2. **Fine-tuned on real data** - Upper bound on quality
3. **TinyStories approach** - Existing synthetic data method
4. **Outline2Story** - Decomposition baseline

**Nice to Have**:
5. **Reward shaping** - Alternative controllability approach
6. **ASP constraints** - Symbolic control approach

### 8.4 Recommended Metrics

**Primary Metrics** (report in all experiments):
- **Perplexity**: Generation fluency
- **Self-BLEU**: Diversity
- **Human ratings**: Overall quality (1-5 scale)
- **Constraint satisfaction**: % of specifications met

**Secondary Metrics** (for detailed analysis):
- **Coherence scores**: Entity consistency, sentence similarity
- **Component accuracy**: Do generated stories have intended components?
- **Preference tests**: A vs. B comparisons
- **Narrative arc**: Beginning/middle/end structure

---

## 9. Expected Challenges and Mitigation

### 9.1 Technical Challenges

**Challenge 1: Component Extraction Quality**
- Problem: LLMs may extract inconsistent/incorrect components
- Mitigation:
  - Use GPT-4 with detailed prompts and examples
  - Human validation on subset
  - Inter-annotator agreement checks

**Challenge 2: Synthetic Data Bias**
- Problem: LLM-generated data inherits model biases
- Mitigation:
  - Monitor demographic/genre distributions
  - Explicit debiasing in prompts
  - Compare against real data distributions

**Challenge 3: Evaluation Subjectivity**
- Problem: Story quality is subjective
- Mitigation:
  - Multiple human raters
  - Clear rubrics
  - Mix of automatic and human metrics
  - Statistical significance testing

**Challenge 4: Computational Cost**
- Problem: LLM calls expensive (API costs, time)
- Mitigation:
  - Use caching (DataDreamer framework)
  - Start with smaller experiments
  - Consider batch API (cheaper, slower)
  - Use smaller models for prototyping (GPT-3.5)

### 9.2 Methodological Challenges

**Challenge 5: Choosing Decomposition Level**
- Problem: Many possible decomposition schemes
- Mitigation:
  - Start with proven components (theme, events, style from SimpleStories)
  - Ablation studies to test importance
  - Pilot experiments to refine

**Challenge 6: Baseline Comparisons**
- Problem: Prior work uses different datasets/metrics
- Mitigation:
  - Re-implement baselines on same data
  - Use standard benchmarks (ROCStories)
  - Report widely-used metrics for comparison

---

## 10. Timeline and Priorities

### Phase 1: Foundation (Weeks 1-2)
**Priority: Set up infrastructure and validate approach**
- Set up DataDreamer framework
- Download and explore datasets
- Run simple component extraction experiment
- Validate extraction quality

**Deliverable**: Working component extraction pipeline

### Phase 2: Synthetic Data Generation (Weeks 3-4)
**Priority: Generate and validate synthetic data**
- Implement component-based generation
- Generate synthetic dataset (start small: 10K stories)
- Evaluate quality vs. real data
- Refine approach based on results

**Deliverable**: Synthetic story dataset + quality analysis

### Phase 3: Controllability Experiments (Weeks 5-6)
**Priority: Test controllability hypothesis**
- Implement baselines (GPT-4 prompting, Outline2Story)
- Run controlled generation experiments
- Human evaluation of controllability
- Compare approaches

**Deliverable**: Controllability comparison results

### Phase 4: Analysis and Iteration (Weeks 7-8)
**Priority: Refine and analyze**
- Analyze what works and what doesn't
- Ablation studies (which components matter?)
- Error analysis
- Iterate on approach

**Deliverable**: Comprehensive analysis and insights

---

## 11. Success Criteria

### 11.1 Minimum Viable Research

**Must Achieve**:
✓ Component extraction pipeline that produces reasonable quality
✓ Synthetic data generation that matches baseline quality (perplexity, human ratings)
✓ Controllability improvements over zero-shot LLM baseline
✓ Clear analysis of what works and what doesn't

### 11.2 Strong Research Contribution

**Should Achieve**:
✓ Synthetic data competitive with real data for training
✓ Controllability comparable to specialized methods (Outline2Story)
✓ Novel insights about which components matter most
✓ Generalizes across multiple datasets/domains

### 11.3 Exceptional Research

**Stretch Goals**:
✓ Synthetic data *better* than real data (more diverse while maintaining quality)
✓ Controllability *better* than existing specialized methods
✓ Principled framework for decomposition applicable to other domains
✓ Deployed system or publicly released dataset

---

## 12. Summary and Action Items

### 12.1 Key Takeaways

1. **Hypothesis is well-grounded**: Multiple papers demonstrate value of decomposition and synthetic data
2. **Clear gap exists**: No systematic study of decomposition for synthetic data generation
3. **Feasible scope**: Can start with proven components (theme, events, style) and standard datasets
4. **Good baselines available**: Can compare against TinyStories, Outline2Story, direct prompting
5. **Evaluation framework exists**: Can use established metrics from literature

### 12.2 Immediate Next Steps

**Step 1**: Set up DataDreamer and download SimpleStories dataset
**Step 2**: Experiment with component extraction using GPT-4
**Step 3**: Generate small synthetic dataset (1K stories) to validate approach
**Step 4**: Run initial quality evaluation (perplexity + human ratings)
**Step 5**: Based on results, refine and scale up

### 12.3 Critical Resources

**Must Have**:
- GPT-4 API access (for component extraction and generation)
- SimpleStories + WritingPrompts datasets
- DataDreamer framework
- Compute for fine-tuning (if training models)

**Nice to Have**:
- Outline2Story codebase (for baseline comparison)
- Human raters (for evaluation)
- ROCStories dataset (for standardized evaluation)

---

## References

### Key Papers Reviewed

1. arXiv:2506.10161 - Can LLMs Generate Good Stories? (Narrative Planning Perspective)
2. arXiv:2405.13042 - StoryVerse (LLM Character Simulation)
3. arXiv:2503.14023 - Synthetic Data Generation with LLMs (Survey)
4. arXiv:2406.15126 - LLM-Driven Synthetic Data Generation (Survey)
5. arXiv:2402.10379 - DataDreamer (Tool)
6. arXiv:1809.10736 - Controllable Plot Generation (Reward Shaping)
7. arXiv:2406.00554 - Story Generation via ASP
8. arXiv:2504.09184 - SimpleStories (Parameterized Generation)

### Datasets Identified

- SimpleStories: 2M annotated synthetic stories
- TinyStories: 2.1M simple synthetic stories
- WritingPrompts: 300K prompt-story pairs
- ROCStories: 100K five-sentence stories

### Code Repositories

- DataDreamer: Synthetic data generation framework
- SimpleStories Generation: Parameterized story generation
- Outline2Story: Event-based story generation
- StoryPlot-RewardShaping: Reward-based controllability

---

## Conclusion

The research hypothesis is **strongly supported by existing literature**. Story decomposition and synthetic data generation are both proven approaches individually, and combining them is a natural next step with clear potential for impact.

**The research is feasible, timely, and addresses real gaps in the current literature.**

Key success factors:
1. Start with proven decomposition components (theme, events, style)
2. Use established datasets and tools (SimpleStories, DataDreamer)
3. Compare systematically against baselines
4. Focus on rigorous evaluation (human + automatic metrics)
5. Iterate quickly based on experimental results

**Recommendation**: Proceed with the research. The hypothesis is well-grounded, the methods are validated, and clear paths to contribution exist.
