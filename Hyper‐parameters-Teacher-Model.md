# Llama Factory

- Model: Llama3-8B

- Dataset: TheBigSix (TSCC v2, CIMA, Conversational Uptake, Multicultural classrom discourse dataset, MathDIAL, ClariQ)

- Fine Tuning Method: Lora (Full, Freeze, Lora)
  - Full: Full fine-tuning involves updating all model parameters during training.
  - Freeze: Freezing certain layers (typically lower layers) and only training the top layers. This reduces computational cost and avoids overfitting to some extent.
  - Lora: LoRA involves adding trainable low-rank matrices to the model’s weights, which allows efficient fine-tuning by updating a small number of parameters.

- Adapter Path: None
  - Adapters are small neural network modules inserted into each layer of a pre-trained model. During fine-tuning, instead of updating the entire model's parameters, only the parameters of these adapters are updated. This makes the fine-tuning process more efficient in terms of both memory and computational requirements.
  
- Quantization bit: 8 (none, 8, 4)
  - Quantization is a technique used to reduce the computational and memory requirements of neural networks by representing weights and activations with lower precision. Quantization typically involves converting 32-bit floating-point (FP32) numbers to lower-bit representations such as 16-bit, 8-bit, 4 or even 2.

- Prompt template: Llama3 (llama3, mistral, olmo, openchat, ...)
  - Prompt templates are a powerful tool for structuring input data for fine-tuning language models. As we are fine-tuning Llama3-8B, we are using the llama3 template.

- RoPE scaling: dynamic (none, linear, dynamic)
  - None: No additional scaling is applied to the rotary position embeddings. The model uses the embeddings as they are. Suitable for tasks where the default positional encoding is sufficient, and sequences are of typical lengths encountered during pre-training.
  - Linear: Applies a linear scaling factor to the rotary position embeddings. This can help the model adjust its sensitivity to positional information linearly with respect to the position in the sequence. Useful for tasks where the input sequences are longer than those seen during pre-training or where a linear adjustment to positional sensitivity is beneficial.
  - Dynamic: Adjusts the scaling factor dynamically based on the sequence length or other factors. This allows the model to adapt its positional sensitivity more flexibly, improving performance on tasks with varying sequence lengths. Ideal for tasks with highly variable sequence lengths or where the model needs to dynamically adjust its understanding of positional information.

- Booster: unsloth (none, flashattn2, unsloth)
  - None: No additional booster or optimization technique is applied. The model operates with its default configurations.
  - Flashattn2: Flash Attention is a technique designed to make the attention mechanism in transformer models more efficient by reducing memory usage and computational overhead.
  - Unsloth: Uses Flash Attention among other techniques focusing on improving the training speed or reducing the computational load without sacrificing model accuracy (allegedly even improving it "[can speed up LLM training by up to 30 times while also reducing the amount of memory needed by 60%.](https://medium.com/@elmo92/unsloth-accelerator-for-training-and-finetuning-of-large-language-model-fb08b54dda4d)"). 

- Visual inputs: no (no, yes)
  - Capability of the model to handle and integrate visual data as part of its input. This option is relevant for multimodal models that are designed to process not just text, but also images, videos, or other forms of visual data. 

- Stage: Supervised Fine-Tuning (Supervised Fine-Tuning, Reward Modeling, PPO, DPO, ORPO, Pre-training)
  - Supervised Fine-Tuning: This involves fine-tuning a pre-trained model on a specific dataset with labeled examples. The model learns to map input sequences to target outputs based on supervised learning principles. Fine-tuning for specific tasks such as classification, question answering, summarization, etc., where labeled data is available.
  - Reward Modeling: Involves training a model to predict rewards based on certain criteria, typically used as a precursor to reinforcement learning techniques. The reward model helps in evaluating the quality of generated outputs. Preparing for reinforcement learning steps like PPO by developing a reward signal that guides the policy learning.
  - PPO (Proximal Policy Optimization): A reinforcement learning algorithm that optimizes the policy by interacting with an environment. PPO uses the reward signal to adjust the model’s behavior, making it suitable for fine-tuning models based on user feedback or other interaction-based criteria. Tasks requiring model behavior optimization based on interaction, such as chatbots or game-playing agents.
  - DPO (Dynamic Proximal Optimization): A variant of PPO that includes dynamic adjustments to the policy optimization process, potentially allowing for more flexible and adaptive learning. Similar to PPO but might be preferred in scenarios requiring more adaptive learning strategies.
  - ORPO (Optimized Reward Proximal Optimization): Another variant of PPO that focuses on optimizing the reward signal more efficiently. This can involve modifications to the reward calculation or policy update mechanisms. Scenarios where reward optimization is critical and standard PPO might not suffice.
  - Pre-training: The initial phase of training a language model on a large, diverse corpus of text data. This stage aims to learn general language representations that can later be fine-tuned for specific tasks. Building a strong foundation for a language model that can be adapted to various downstream tasks through fine-tuning.

- Learning Rate: 1e-4
  - The learning rate is a crucial hyperparameter in training machine learning models, including fine-tuning large language models like Llama3-8B. It controls the step size at each iteration while moving toward a minimum of the loss function. In simpler terms, it determines how much the model's weights are updated with respect to the error each time the model weights are updated.
  - When using QLoRA, it's crucial to select an appropriate learning rate to ensure stable and effective training. Given that QLoRA involves both quantization and low-rank adaptation, a slightly conservative learning rate is generally recommended. Typical Range: 1e-4 to 5e-4, though starting lower can help ensure stability initially.
  - Recomendation: Begin with a lower learning rate to ensure stability and to observe how the model behaves during training. You can use learning rate schedulers or gradually increase the learning rate if the model seems to be converging too slowly.

- Epochs: 10
  - Each epoch refers to one complete pass through the entire training dataset. During an epoch, the model processes every example in the dataset exactly once, which involves updating the model's parameters based on the computed loss from each example or batch of examples.

- Maximum Gradient Norm: 1.0
  -  It  is a parameter used to clip gradients during training to prevent them from becoming excessively large, which can destabilize the training process. By setting a maximum gradient norm, you ensure that the gradient updates remain within a controlled range, leading to more stable and effective training. This technique is particularly useful when fine-tuning large models like Llama3-8B, especially when combined with other strategies like learning rate scheduling and gradient accumulation. A common value for the maximum gradient norm is around 1.0, but this can be adjusted based on the specific needs of your training process.

- Max samples: 100000 
  - Given our dataset (TheBigSix), each sample is a "conversations" between teacher and student. Including the "system" value. In total we have 89.664 samples.

- Compute type: fp32 (fp16, bf16, fp32, pure_bf16)
  - The compute type determines the precision of floating-point operations used during the training of the model. This affects how calculations are performed on the model's parameters.
  - FP16: (Half-Precision Floating Point): Uses 16-bit floating-point numbers to reduce memory usage and increase computation speed on compatible hardware.
  - BF16: (Brain Floating Point): Uses 16-bit floating-point numbers but with a larger exponent range than FP16, offering better numerical stability.
  - FP32: (Single-Precision Floating Point): Uses 32-bit floating-point numbers, providing high numerical precision and stability.
  - Pure BF16: Similar to BF16 but ensures that all operations are performed using BF16 precision without fallback to FP32.
  - Difference with Quantization: 
    - Quantization: Applies to how model weights and activations are stored and used, primarily affecting the inference phase but also sometimes the training phase.
    - Compute Type: Refers to the precision used for arithmetic operations during training and inference.

- Cutoff length: 3500
  - It specifies the maximum number of tokens for each input sequence during training or inference. It helps manage computational efficiency and memory usage by ensuring consistent input sizes. In the "TheBigSix" the biggest conversation has 177588 words that is too much. Only 5 conversations are that huge, so removing those 5 the biggest conversation has 2394 words. The longest conversations have 67926, 102975, 105268, 160137, 177588 words.
  - The decided cutoff is 3500 to assure that all the tokens will fit after the tokenization. There should be 6 tokens per sequence (value of each speaker) so the cutoff could be even 3000 as there is 97 sequences in the largest conversation (except the biggest 5 ones). But in order to give it some margin, it was decided to select 3500.

- Batch size: 90
  - Batch size is the number of training examples utilized in one iteration. It determines how many samples the model processes before updating the internal model parameters.
  - Given our dataset (TheBigSix), each sample is a whole conversation between teacher and student, including the "system" value. In total we have 89.664 (aproximating to 90.000) samples. We are choosing a big batch size since we have good GPUs.

- Gradient accumulation: 8
  - It is a technique that allows for larger effective batch sizes by accumulating gradients over multiple mini-batches before updating the model parameters. This is particularly useful for training large models on hardware with limited memory. 
  - If your hardware cannot accommodate very large batch sizes due to memory constraints, gradient accumulation allows you to simulate larger batch sizes by accumulating gradients over multiple smaller batches.

- Val size: 0.1 (0 - 1)
  - Validation size parameter specifies the portion of the dataset that is set aside for validation during the training process. Validation data is used to evaluate the model's performance on unseen data after each epoch, which helps in monitoring the model's generalization ability and tuning hyperparameters.

- LR scheduler: reduce_lr_on_plateau (linear, cosine, cosine_with_restars, polynomial, constant, constant_with_warmup, inverse_sqrt, reduce_lr_on_plateau)
  - Learning Rate scheduler is a method or strategy to adjust the learning rate during the training process. It changes the learning rate according to a pre-defined schedule or based on certain conditions to improve the training process.
  - linear: Decreases the learning rate linearly from an initial value to a final value over the course of training. Simple and effective for many standard training scenarios.
  - cosine: Adjusts the learning rate following a cosine curve, which gradually decreases and then increases the learning rate periodically. Useful for cyclical training processes, often used in conjunction with warm restarts.
  - cosine_with_restars: Similar to the cosine scheduler but includes periodic restarts where the learning rate is reset to a higher value. Helps the model escape local minima and explore new parts of the parameter space.
  - polynomial: Decreases the learning rate according to a polynomial decay function. Provides more flexibility than linear decay, allowing for slower decreases in the learning rate.
  - constant: Keeps the learning rate constant throughout the training process. Simple and effective when you do not want to change the learning rate.
  - constant_with_warmup: Starts with a small learning rate and gradually increases it to a specified value (warmup phase), then keeps it constant. Helps stabilize training initially before settling into a constant learning rate.
  - inverse_sqrt: Decreases the learning rate proportionally to the inverse square root of the step number. Often used in transformer models and sequence-to-sequence tasks.
  - reduce_lr_on_plateau: Reduces the learning rate when a specified metric (e.g., validation loss) has stopped improving. Useful for fine-tuning and scenarios where you need to adjust the learning rate based on performance metrics.

- Extras:
  - Logging steps: 10
    - It refers to the intervals at which training metrics are recorded and reported during the training process. This logging helps you monitor the training progress, diagnose issues, and make adjustments to the training configuration if necessary.
    - As the dataset "TheBigSix" has aproximately 90.000 samples and the batch size is 90, then there will be 1000 steps in each epoch.
  - Save steps: 100
    - It refers to the intervals at which the current state of the model is saved to disk during the training process. This feature is essential for various reasons, including the ability to resume training from a checkpoint, analyze the model's progress over time, and ensure that work is not lost in case of interruptions.
  - Warmup steps: 10
    - It refers to the initial phase of training during which the learning rate is gradually increased from a small value to the initial learning rate. This helps to stabilize the training process and prevent large updates to the model parameters early on, which can cause instability.
  - NEFTune Alpha: 0
    - It is a specific parameter used in the Llama Factory framework for fine-tuning large language models (LLMs). NEFTune refers to a technique for noise-enhanced fine-tuning, and the alpha parameter (neftune_noise_alpha) controls the intensity or amount of noise added during this fine-tuning process. This technique is designed to improve the robustness and generalization of the model by introducing controlled noise into the training process.
  - Optimizer: adamw_torch (adamw_torch, adamw_8bit, adafactor)
    - It refers to the algorithm used to adjust the weights of the neural network during training.
    - adamw_torch: This is the AdamW optimizer implemented in PyTorch. AdamW is a variant of the Adam optimizer with weight decay, which is often used to prevent overfitting by adding a penalty on the size of the weights. It is widely used and generally provides good performance across various tasks.
    - adamw_8bit: This is a more memory-efficient version of the AdamW optimizer, utilizing 8-bit precision for certain calculations. This can significantly reduce the memory footprint and increase computational speed, making it suitable for training very large models where memory is a constraint.
    - adafactor: This is an alternative optimizer to Adam that is particularly efficient in terms of memory usage. Adafactor dynamically scales the learning rates and uses less memory, making it well-suited for training very large models. It has been shown to work effectively in various large-scale training scenarios.

  - Resize token embeddings: yes (no/yes)
    - Adjusts the size of the token embeddings. This is often used when the vocabulary size changes or if there is a need to match the embeddings size to a specific layer size in the model. Usually used when fine-tuning a pre-trained model on a new dataset with a different vocabulary.
  - Upcast LayerNorm: no (no/yes)
    - Upcast weights of layernorm in float32.
    - Uses higher precision (e.g., float32 instead of float16) for Layer Normalization operations. To improve numerical stability and precision during training, which can be particularly important for very deep networks. Usually used in scenarios where model training suffers from instability due to lower precision arithmetic.
  - Enable S^2 Attention: yes (no/yes)
    - Use shift short attention proposed by LongLoRA.
    - Enables a specialized form of attention mechanism called S^2 (Sparse and Structured) Attention. To improve the efficiency and scalability of the attention mechanism by making it sparse and structured. Usually used when training very large models where standard attention mechanisms become computationally expensive.
  - Pack sequences: yes (no/yes)
    - Pack sequences into samples of fixed length.
    - Packs sequences together to utilize computational resources more efficiently. The purpose is to increase training efficiency by reducing the amount of padding in batches, which can save memory and computation time. Usually used when dealing with variable-length sequences to improve throughput during training.
  - Enable LLaMA Pro: no (no/yes)
    - Make the parameters in the expanded blocks trainable.
    - Activates advanced features and optimizations available in the Pro version of LLaMA. The purpose is to leverage enhanced capabilities for better performance, scalability, and potentially additional metrics or logging features. Usually used for users with access to the Pro version, aiming for the best possible training performance and additional tools.
  - Enable external logger: no (no/yes)
    - Use TensorBoard or wandb to log experiment.
    - Enables logging of training metrics to an external logging service or system. The purpose is to provide better tracking, visualization, and analysis of the training process through external tools. Usually used when detailed monitoring and logging of the training process is needed, often for large-scale experiments or production environments.

- LoRA configurations:
  - Rank: 128
    - Specifies the rank of the low-rank approximation. A lower rank reduces the number of parameters, making the model more efficient while potentially sacrificing some fine-tuning accuracy. Common values might be 4, 8, 16, etc., depending on the trade-off between efficiency and accuracy.
  - Alpha: 1.0
    - A scaling factor applied to the low-rank updates. Balances the influence of the low-rank adaptations on the model’s weights. Often set to values like 1.0 or adjusted based on empirical performance during validation.
  - Dropout: 0
    - The dropout rate applied to the low-rank adaptation layers. The purpose is to prevent overfitting by randomly dropping out a fraction of the low-rank updates during training. Common values are 0.1, 0.2, etc., depending on the risk of overfitting.
  - LoRA + LR ratio: 0
    - Sets the proportion between the learning rates for the LoRA-specific parameters and the main model parameters. For instance, if the main model's learning rate is 'n' and the LoRA+ LR ratio is set to 'k', then the learning rate for the LoRA parameters will be 'k×n'.
    - Ensures that the updates to the low-rank adaptation parameters are appropriately scaled relative to the updates of the main model parameters. Also helps in fine-tuning by adjusting how aggressively the LoRA parameters should be updated compared to the rest of the model, potentially leading to better convergence and performance.
  - Create New Adapter: yes (no/yes)
    - Is a critical option for implementing Low-Rank Adaptation effectively. By enabling this parameter, new adapter layers are created to apply low-rank updates, preserving the integrity of the original model and allowing efficient and modular fine-tuning. This approach enhances the flexibility and efficiency of adapting large pre-trained models to new tasks.
  - rslora: no (no/yes)
    -  Random Sparse Low-Rank Adaptation, is a variant of LoRA that introduces sparsity into the low-rank adaptations. The primary goal is to further reduce the number of parameters and computational overhead by making the adaptation matrix sparse. This can help in situations where computational resources are highly constrained. Instead of a dense low-rank matrix, rslora uses a sparse matrix where many of the elements are zero. The non-zero elements are typically placed randomly.
  - DoRA: no (no/yes)
    - Dynamic Low-Rank Adaptation, is an advanced variant of LoRA that dynamically adjusts the rank of the low-rank adaptations during training. The aim is to adaptively optimize the rank based on the learning dynamics, potentially improving the efficiency and effectiveness of the adaptation. During training, the rank of the low-rank matrices can be adjusted based on specific criteria, such as the model's performance on validation data or the gradients' behavior.
  - Lora Modules: none
    - This parameter specifies the names of the modules within the model where Low-Rank Adaptation (LoRA) should be applied. Its goal is to target specific parts of the model for low-rank adaptation, allowing for focused and efficient fine-tuning. You list the names of the modules where LoRA should be applied. Multiple modules can be specified, separated by commas. Example: If you want to apply LoRA to the attention layers and the feed-forward layers, you might specify something like 'attention', 'feed_forward'.
  - Additional Modules: none
    - This parameter specifies the names of the modules apart from the LoRA layers that should be set as trainable during the fine-tuning process. Its goal is to allow certain parts of the model, other than those specified for LoRA, to be trained. This provides additional flexibility in the fine-tuning process. You list the names of the modules to be set as trainable, separated by commas. Example: If you want to fine-tune the embedding layer and the final linear layer along with the LoRA adaptations, you might specify something like 'embedding', 'final_linear'.

- Freeze configurations: default
  - Freeze configurations allow you to specify which layers or components of the model should not be updated during training. This can be useful in scenarios where only a subset of the model's parameters needs to be fine-tuned.

- RLHF configurations: default
  - RLHF (Reinforcement Learning from Human Feedback) is a technique that uses human feedback to guide the training process of models. This feedback helps in refining the model's outputs to better align with human preferences.

- GaLore configurations: default
  - Stands for Gradient Low-Rank Projection, which is a technique to optimize the gradient updates during training by projecting them into a lower-dimensional space.

- BAdam configurations: default
  - BAdam is a variant of the Adam optimizer that includes block-wise adaptation, which means it adapts the learning rate for different blocks or layers of the model.