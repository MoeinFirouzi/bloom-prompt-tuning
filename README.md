# BLOOM Prompt Tuning with PEFT

This repository demonstrates how to perform **Prompt Tuning** on **BLOOM-560M** using the **Parameter-Efficient Fine-Tuning (PEFT)** library and Hugging Face Transformers. Rather than updating all model parameters, Prompt Tuning learns a small set of trainable virtual prompt embeddings while keeping the pretrained language model frozen, making fine-tuning significantly more memory- and compute-efficient. The notebook provides an end-to-end workflow covering model loading, dataset preparation, prompt tuning, training, saving adapters, and inference with the fine-tuned model.

This project is intended as a practical, beginner-friendly example of parameter-efficient fine-tuning for large language models and can serve as a starting point for adapting BLOOM to custom text generation tasks with minimal computational resources.

## References

- **BLOOM: A 176B-Parameter Open-Access Multilingual Language Model**  
  Paper: https://arxiv.org/abs/2211.05100

- **Multitask Prompted Training Enables Zero-Shot Task Generalization (BLOOMZ / xP3)**  
  Paper: https://arxiv.org/abs/2210.01786

- **The Power of Scale for Parameter-Efficient Prompt Tuning**  
  Paper: https://arxiv.org/abs/2104.08691
