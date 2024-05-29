# Llama Factory

- Model: Llama3-8B

- Dataset: TheBigSix (TSCC v2, CIMA, Conversational Uptake, Multicultural classrom discourse dataset, MathDIAL, ClariQ)

- Fine Tuning Method: Lora (Full, Freeze, Lora)
  - Full fine-tuning involves updating all model parameters during training.
  - Freezing certain layers (typically lower layers) and only training the top layers. This reduces computational cost and avoids overfitting to some extent.
  - LoRA involves adding trainable low-rank matrices to the model’s weights, which allows efficient fine-tuning by updating a small number of parameters.

- Adapter Path: None
  - Adapters are small neural network modules inserted into each layer of a pre-trained model. During fine-tuning, instead of updating the entire model's parameters, only the parameters of these adapters are updated. This makes the fine-tuning process more efficient in terms of both memory and computational requirements.

- Quantization bit: 8 (none, 8, 4)
  - Quantization is a technique used to reduce the computational and memory requirements of neural networks by representing weights and activations with lower precision. Quantization typically involves converting 32-bit floating-point (FP32) numbers to lower-bit representations such as 16-bit, 8-bit, 4 or even 2.

- Prompt template: Llama3 (llama3, mistral, olmo, openchat, ...)
  - Prompt templates are a powerful tool for structuring input data for fine-tuning language models. As we are fine-tuning Llama3-8B, we are using the llama3 template.


