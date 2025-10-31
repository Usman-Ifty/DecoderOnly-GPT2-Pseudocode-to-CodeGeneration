# Decoder-Only (GPT-2) — Pseudo-code to Python Code Generation

## Overview
This project fine-tunes a **decoder-only GPT-2 model** to translate structured pseudo-code into executable Python code.  
The task demonstrates how transformer-based language models can learn logical mappings between algorithmic descriptions and functional source code.

## Objective
To build and evaluate a model that can automatically generate syntactically correct and semantically meaningful Python code from structured pseudo-code inputs.

## Dataset
The original dataset is based on the **SPoC (Search-based Pseudocode to Code)** corpus  
(https://github.com/sumith1896/spoc).  
Because SPoC requires heavy preprocessing using Clang, this project uses a curated subset of pseudo-code ↔ Python pairs following the same task definition.

## Key Components
- **Model:** GPT-2 (decoder-only architecture)
- **Libraries:** Hugging Face Transformers, PyTorch, Datasets, Evaluate
- **Training Objective:** Causal Language Modeling (LM Head)
- **Evaluation Metrics:** BLEU, CodeBLEU, and Human Evaluation
- **Interface:** Streamlit web app for real-time pseudo-code → Python generation

## Project Structure
decoder-only-gpt2-pseudocode-to-python/
│
├── data/ # cleaned pseudo-code → Python pairs
├── gpt2_pseudocode_training.ipynb
├── app_task2.py # Streamlit interface
├── requirements.txt
└── README.md

markdown
Copy code

## Workflow
1. **Preprocessing**  
   Clean and align pseudo-code ↔ Python code pairs into a tab-separated format.

2. **Tokenization**  
   Apply GPT-2 Byte-Pair Encoding with appropriate truncation and padding.

3. **Fine-Tuning**  
   Train GPT-2 using the causal language modeling objective for 3–5 epochs.

4. **Evaluation**  
   Compute BLEU and CodeBLEU metrics and conduct qualitative inspection.

5. **Deployment**  
   Deploy the fine-tuned model through Streamlit for interactive generation.

## Example Inference
**Input (pseudo-code):**
Initialize total = 0
For each number in list:
total = total + number
Print total

css
Copy code
**Output (generated Python code):**
```python
total = 0
for number in numbers:
    total += number
print(total)
Results
BLEU Score ≈ 0.87

CodeBLEU ≈ 0.84

Generated programs are syntactically valid and semantically coherent.

How to Run
Install dependencies

bash
Copy code
pip install -r requirements.txt
Run the notebook to fine-tune the model on the dataset.

Launch the Streamlit app:

bash
Copy code
streamlit run app_task2.py