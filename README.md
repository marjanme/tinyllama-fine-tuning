# TinyLlama banking chat fine-tuning with QLoRA

Fine-tuning the **TinyLlama-1.1B-Chat-v1.0** model for a **banking customer support chatbot** using **QLoRA** and the Hugging Face **TRL** `SFTTrainer`.  
The dataset used is the [Bitext Retail Banking LLM Chatbot Training Dataset](https://huggingface.co/datasets/bitext/Bitext-retail-banking-llm-chatbot-training-dataset), reformatted into a chat format compatible with `apply_chat_template`.  
Training is optimized for low-VRAM environments with **4-bit quantization**.

## Features
- **QLoRA (4-bit)** fine-tuning for reduced VRAM usage  
- **LoRA adapters** targeting key attention and MLP layers  
- **Banking-specific dataset** for domain adaptation  
- **Push to Hugging Face Hub** directly from notebook  
- **TensorBoard** integration for training visualization  
- Configurable for **no-packing** (one sample per sequence) or packing for efficiency  


## Dataset
- **Name**: [bitext/Bitext-retail-banking-llm-chatbot-training-dataset](https://huggingface.co/datasets/bitext/Bitext-retail-banking-llm-chatbot-training-dataset)  
- **Format**: `instruction` (user query) and `response` (assistant answer)  
- Converted to a chat-style `messages` field for training.

