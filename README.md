# Hugging Face Generative AI Research

An exploratory study of text generation, prompt formulation, model behaviour, and instruction-following using Hugging Face language models.

## 1. Project Overview

This project investigates how two language models behave across different text-generation tasks.

The experiment began with DistilGPT-2, exploring temperature settings and prompt formulation. During these experiments, repetitive generation and whitespace-only outputs were observed.

SmolLM2-360M-Instruct was subsequently introduced to examine its performance on conversational prompts and comparative evaluation tasks.

The study focuses on inspecting generated outputs, recording observations, and evaluating model behaviour under the tested conditions.

## 2. Research Objectives

- Explore text generation using Hugging Face Transformers.
- Investigate how temperature influences generated text.
- Examine the effect of prompt formulation.
- Explore conversational input using chat templates.
- Compare model behaviour across technical explanation, summarization, and instruction-following tasks.
- Identify limitations through recorded outputs and manual evaluation.

## 3. Models Used

| Model | Type | Parameters |
|---|---|---|
| DistilGPT-2 | Base pretrained language model | Not recorded in this experiment |
| SmolLM2-360M-Instruct | Instruction-tuned causal language model | 360 million |

**Model repositories:**

- [DistilGPT-2](https://huggingface.co/distilbert/distilgpt2)
- [SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct)

## 4. Experimental Environment

The experiment was conducted in Google Colab.

| Component | Recorded configuration |
|---|---|
| Environment | Google Colab |
| Python | 3.13.18 |
| Transformers | 5.22.1 |
| Datasets | 4.8.5 |
| Accelerate | 1.15.0 |
| PyTorch | 2.14.1+cpu |
| Execution device | CPU |
| CUDA availability | False |

The following libraries were installed:

```python
%pip install -q transformers datasets accelerate
```

## 5. Experiments

### Experiment 01: Effect of Temperature on Text Generation

**Model:** DistilGPT-2

**Prompt:** `The future of artificial intelligence`

**Temperature values:** 0.2, 0.7, and 1.2

**Maximum new tokens:** 50

The experiment investigated how different temperature settings influenced generated text.

Recorded observations:

- Temperature 0.2: More predictable output.
- Temperature 0.7: Greater variation in generated text.
- Temperature 1.2: More unpredictable and less coherent output.

The notebook concludes that higher temperature does not necessarily produce better-quality text.

### Experiment 02: Prompt Formulation

**Model:** DistilGPT-2

Three prompt variations were tested:

1. Basic prompt: `Artificial Intelligence`
2. General instruction: `Explain Artificial Intelligence in simple language.`
3. More specific instruction: `Explain Artificial Intelligence in 3 bullet points for a computer science undergraduate student.`

Observed behaviour included repetitive generation and whitespace-only continuations.

A subsequent diagnostic experiment confirmed that the outputs for the second and third prompts consisted of newline characters rather than readable explanations.

**Research observation:** DistilGPT-2 struggled with the tested instruction-based prompts.

### Experiment 03: Introducing SmolLM2-360M-Instruct

The second model was introduced to explore instruction-tuned text generation.

Two input approaches were examined:

- Plain-text input.
- Chat-template input using a user message with a `role` and `content`.

The chat-template experiment produced a conversational explanation of artificial intelligence, including an analogy and practical application examples.

The notebook notes that the observed improvement does not establish that chat-template formatting alone caused the difference.

### Experiment 04: Comparative Model Evaluation

Both models were evaluated across three tasks.

**Task 01: Technical explanation**

Prompt objective: Explain how a neural network learns from data, including training data, weights, and errors.

- DistilGPT-2 generated 120 newline characters without readable content.
- SmolLM2 generated an empty continuation with plain-text input.
- With chat-template input, SmolLM2 produced a relevant explanation but the output was truncated before adequately covering weights and errors.

**Task 02: Text summarization**

The models were asked to summarize a passage about artificial intelligence in healthcare in 2–3 sentences.

- DistilGPT-2 generated repetitive text and omitted several important details.
- SmolLM2 produced a concise summary that retained the main applications and the importance of reliable data, careful evaluation, and human supervision.

**Task 03: Instruction following**

The models were asked to explain three benefits of AI in education while following five output constraints.

- DistilGPT-2 repeatedly generated variations of the instruction to use a simple example and continued numbering from 6 onwards.
- SmolLM2 produced exactly three relevant numbered points, but exceeded the word limit in two points and did not provide a concrete practical example.

## 6. Evaluation Results

The notebook uses manual evaluation scores from 1 to 5. These scores are provisional and reflect the recorded assessment of each generated response.

| Evaluation task | DistilGPT-2 | SmolLM2 |
|---|---|---|
| Technical explanation | Poor; no readable response | Relevant but incomplete |
| Text summarization | Repetitive and incomplete | Strong performance |
| Instruction following | Failed the requested constraints | Partially followed constraints |

The detailed scores are preserved in the original notebook.

### Overall observations

- DistilGPT-2 struggled to produce usable responses in the technical explanation and instruction-following tasks.
- SmolLM2 produced more relevant and coherent responses across the evaluated tasks.
- SmolLM2 performed particularly well in the summarization task.
- Multiple simultaneous output constraints remained challenging.
- Generation limits affected the completeness of some responses.

## 7. Limitations

The experiment has several limitations:

1. **Limited model selection:** Only two models were evaluated.
2. **Limited test cases:** Each evaluation task used one primary prompt.
3. **Different input formats:** DistilGPT-2 received plain-text prompts, while SmolLM2 used chat-template input for the comparative instruction tasks.
4. **Subjective evaluation:** Scores were assigned manually and may involve evaluator bias.
5. **Generation limits:** Maximum token settings affected the completeness of some responses.
6. **Computational environment:** Both models were tested in a CPU-based Google Colab runtime.
7. **Different model characteristics:** The models have different architectures, training histories, and intended uses. Therefore, the observed differences cannot be attributed to instruction tuning alone.

The results should be interpreted as observations from a small exploratory experiment, not as a general benchmark of language models.

## 8. Future Scope

Possible directions for further experimentation include:

- Evaluating additional language models.
- Testing multiple prompts for each task.
- Comparing prompt formats and generation parameters.
- Combining manual assessment with automated evaluation metrics.
- Investigating factual accuracy and hallucination.
- Testing models in different computational environments.
- Improving control over input formats and evaluation conditions.

## 9. Research Notebook

The original notebook contains the experiment code, recorded outputs, evaluation criteria, manual scores, observations, and conclusions.

**[Open the original research notebook on GitHub](https://github.com/SyedaNazish-debug/HuggingFace_GenerativeAI_Research/blob/main/HuggingFace_GenerativeAI_Research.ipynb)**

---

**Project status:** Initial experiments completed. Research documentation and further experimentation are in progress.
