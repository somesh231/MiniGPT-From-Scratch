# MiniGPT – Language Model from Scratch

## Overview

MiniGPT is a lightweight, GPT-style autoregressive language model built from scratch using Python and PyTorch.

The model is trained on the Tiny Shakespeare dataset to learn language patterns and generate text through next-character prediction, without relying on pretrained models or external AI APIs.

## Features

- Character-level tokenization
- Token and positional embeddings
- Multi-head self-attention
- Causal attention masking
- Transformer-based architecture
- Self-supervised model training
- Temperature-based text generation
- Training and validation loss visualization
- Perplexity-based performance evaluation
- Automated functional testing
- Model checkpoint saving and loading
- GPU-accelerated training using Google Colab

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PyTorch | Deep learning framework |
| Google Colab | Development and training |
| CUDA | GPU acceleration |
| Matplotlib | Performance visualization |
| Unittest | Automated testing |

## Model Configuration

| Parameter | Value |
|---|---:|
| Vocabulary size | 65 |
| Trainable parameters | Approximately 422K |
| Batch size | 32 |
| Context length | 64 |
| Embedding dimensions | 128 |
| Attention heads | 4 |
| Transformer layers | 2 |
| Dropout | 0.1 |
| Learning rate | 0.001 |
| Training iterations | 2000 |
| Optimizer | AdamW |
| Loss function | Cross-entropy |

## Dataset

The model uses the Tiny Shakespeare dataset, containing approximately 1.1 million characters of Shakespeare's writing.

Dataset source: https://github.com/karpathy/char-rnn/tree/master/data/tinyshakespeare

The dataset is divided into:

- 90% training data
- 10% validation data

## Model Architecture

Input Text → Character Tokenization → Token Embeddings → Positional Embeddings → Causal Transformer Blocks → Layer Normalization → Linear Output Layer → Next-Character Prediction → Generated Text

## How to Run

1. Open MiniGPT_From_Scratch.ipynb in Google Colab.
2. Enable GPU acceleration under Runtime settings.
3. Execute the notebook cells sequentially.
4. Download the training dataset.
5. Initialize and train the model.
6. Evaluate model performance.
7. Generate text using custom prompts.
8. Save the trained model checkpoint.

## Example Usage

```python
print(generate(
    prompt="KING:",
    max_tokens=200,
    temperature=0.8
))
```

## Testing

The project includes tests for:

- Tokenizer correctness
- Dataset dimensions
- Next-token alignment
- Model output dimensions
- Numerical stability
- Causal attention
- Text generation
- Input validation
- Reproducibility
- Validation loss and perplexity

## Applications

- Text autocompletion
- Predictive typing
- Creative text generation
- Synthetic text generation
- Transformer architecture experimentation
- Language model research and education

## Limitations

MiniGPT is a small educational character-level language model. It is not designed for general-purpose question answering, factual reasoning or instruction following.

## Future Enhancements

- Custom implementation of multi-head self-attention
- Byte Pair Encoding tokenizer
- Larger training datasets
- Improved Transformer architecture
- Gradio-based web interface
- FastAPI model inference service
- Docker and Kubernetes deployment
- Domain-specific language model training

## Learning Outcomes

This project demonstrates practical knowledge of Generative AI, Natural Language Processing, Transformer architecture, neural network training, model evaluation and inference.
