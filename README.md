# 🧠 MiniGPT — From-Scratch GPT Language Model

This project implements a miniature GPT model using only PyTorch and HuggingFace Tokenizers, with **no black-box libraries**.

## ✨ Features
- Byte Pair Encoding (BPE) tokenizer
- Transformer decoder-only architecture (GPT)
- Full training loop from raw text
- Text generation using greedy decoding
- Modular, commented code for learning and experimentation

## 📁 Structure

```
model/
├── attention.py       # Multi-head self-attention
├── block.py           # Transformer block
├── embedding.py       # Token + position embeddings
├── gpt_model.py       # GPT backbone + output head

tokenizer/
├── tokenizer.py       # Train + use BPE tokenizer

train.py               # Training loop
generate.py            # Greedy generation script
config.py              # All hyperparameters
data/corpus.txt        # Training data (you create this)
```

## 🚀 Quickstart

### 1. Prepare Corpus
Add your training text to `data/corpus.txt`.

### 2. Train Tokenizer
```bash
python tokenizer/tokenizer.py
```

### 3. Train Model
```bash
python train.py
```

### 4. Generate Text
```bash
python generate.py
```

## 🧠 Designed For Learning

Every file includes detailed comments to help understand:
- How GPT works internally
- What each line of code does
- What questions might come up in interviews

---

MIT License. Use freely, cite respectfully.
