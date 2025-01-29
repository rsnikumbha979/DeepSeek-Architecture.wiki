Welcome to the DeepSeek-Architecture wiki!


Does Deepseek impact how the next iteration of models are built as Llama did? Deepseek shocked the world with its performance, is it because of architectural changes? 🤔 Deepseek V3/R1 includes multiple innovations compared to traditional LLM architecture we know from Llama or other open Models. Here are the main differences and what they mean:

Main Architectural Differences:
1️⃣ Mixture of Experts (MoE): Uses only selected parameters per token, reducing computation while maintaining model quality. Implemented special load balancing loss to ensure even expert utilization of distributed Hardware.
2️⃣ Multihead Latent Attention (MLA): Reduces memory and computational costs by projecting KQV matrices into a lower-dimensional space.
3️⃣ Multi-Token Prediction (MTP): Allows parallel token generation, improving throughput by 2-3x.
4️⃣ FP8 Quantization: Provides up to 75% memory reduction compared to FP32 while maintaining stability through adaptive bit-width scaling and loss-aware quantization techniques.

DeepSeek's architectural innovations (MoE, MLA, MTP, and FP8 Quantization) focus on optimizing large-scale training and deployment and serving efficiency. Not single-user or local runtime performance, e.g., MoE requires the same memory footprint as the Dense model despite using fewer parameters per inference, MTP's parallel token generation mainly benefits high-throughput scenarios.

The real innovation comes from its training methodology. The team managed to independently find some of the core ideas from OpenAI o1. (Confirmed by [Mark Chen](https://www.linkedin.com/in/markchen90/) Chief Research Officer at @OpenAI). Deepseek used Group Relative Policy Optimization (GRPO) - A more efficient alternative to PPO/DPO for reinforcement learning in a multi-stage training approach combining SFT and RL. The reasoning capabilities emerge through reinforcement learning. Read more here:
https://lnkd.in/eKnT7bHC