# Young (Seyeong) Han

Partner Engineer, Generative AI at **Meta**. I help developers build with Meta's models: runnable cookbook recipes, integrations with the frameworks developers already use, and on-device inference with ExecuTorch.

[LinkedIn](https://www.linkedin.com/in/seyeong-han/) · [Hugging Face](https://huggingface.co/younghan-meta) · [YouTube](https://www.youtube.com/@illuminate_young) · `illuminate.han@gmail.com`

---

## Recent work

**Meta Model API cookbook** ([meta-models/meta-model-cookbook](https://github.com/meta-models/meta-model-cookbook))
- [Muse Image 2 + Muse Video 2 recipes](https://github.com/meta-models/meta-model-cookbook/tree/main/09_muse_image_video): five launch recipes covering a multi-shot story with consistent characters, a stage-by-stage explainer, a product ad, multi-turn image editing, and the image and video tools in Muse Code.
- [Muse Ember recipes](https://github.com/meta-models/meta-model-cookbook/tree/main/08_muse_ember): porting Python to Rust, organizing a photo library with subagents, and finding one photo in thousands.
- [Voice Chess](https://github.com/meta-models/meta-model-cookbook/tree/main/06_muse_voice/02_voice_chess_cua): a voice-controlled computer-use recipe.

**Muse Voice in the ecosystem**
- Streaming speech-to-text plugin for Muse Voice in [LiveKit Agents](https://github.com/livekit/agents/pull/7097).
- Realtime Muse Voice transcription in [LiteLLM](https://github.com/BerriAI/litellm/pull/39395), with [setup docs](https://github.com/BerriAI/litellm-docs/pull/1138).

**Open-weights models** ([meta-models/meta-oss-cookbook](https://github.com/meta-models/meta-oss-cookbook))
- [Local macOS voice agent](https://github.com/meta-models/meta-oss-cookbook/tree/main/muse-glimmer/recipes/voice-agent-macos) running Muse Glimmer on device.
- Inference-server guides for vLLM, SGLang, llama.cpp, Unsloth, Intel and NVIDIA.

**On-device inference with ExecuTorch**
- MLX, Metal and CUDA support for speech and small language models in [pytorch/executorch](https://github.com/pytorch/executorch):
  - LFM2.5 on MLX: 330 tok/s median decode for the 350M model ([#19195](https://github.com/pytorch/executorch/pull/19195)).
  - Voxtral TTS on CUDA: over 3× real time on an RTX 5080 ([#19093](https://github.com/pytorch/executorch/pull/19093)).
  - Supertonic TTS on MLX ([#22063](https://github.com/pytorch/executorch/pull/22063)), streaming Silero VAD ([#18507](https://github.com/pytorch/executorch/pull/18507)) and a low-latency Parakeet helper ([#18861](https://github.com/pytorch/executorch/pull/18861)).
- Desktop apps in [executorch-examples](https://github.com/meta-pytorch/executorch-examples): Voxtral Realtime for [macOS](https://github.com/meta-pytorch/executorch-examples/pull/219) and [Windows](https://github.com/meta-pytorch/executorch-examples/pull/230), and [ExecuWhisper](https://github.com/meta-pytorch/executorch-examples/pull/237) macOS dictation.
- Led the LM Studio integration for local Whisper and Voxtral Realtime on macOS and Windows.
- [19 exported models on Hugging Face](https://huggingface.co/younghan-meta) for ASR, TTS, VAD and text, across XNNPACK, Metal, MLX and CUDA.

**Llama API integrations (2025)**
- Added Llama API as a provider in [LiteLLM](https://github.com/BerriAI/litellm/pull/10451), [LlamaIndex](https://github.com/run-llama/llama_index/pull/18585), [CrewAI](https://github.com/crewAIInc/crewAI/pull/2825), [Haystack](https://github.com/deepset-ai/haystack-core-integrations/pull/1742) and [LangChain](https://github.com/langchain-ai/langchain-meta).

---

## Before Meta

- Technical lead of [memary](https://github.com/kingjulio8238/Memary), an open-source memory layer for autonomous agents (2.6K★).
- **1st place**, Meta × AITX Hackathon 2024, with [BookMind](https://github.com/seyeong-han/BookMind) ([demo](https://youtu.be/DL4-DswxfEM)).
- Full-stack AI at [Resia](https://www.youtube.com/@Resia.design), MLOps and edge ML at Nearthlab, Triton and TensorRT serving at SNUAILAB.

<a href="https://youtu.be/DL4-DswxfEM"><img src="https://github.com/user-attachments/assets/11c6f1f3-59db-4638-9b1a-68f1d25efec4" alt="BookMind demo, Meta × AITX Hackathon 2024" width="49%" /></a>
<a href="https://www.youtube.com/@Resia.design"><img src="https://github.com/user-attachments/assets/8520fcb1-4764-4cd0-b4c0-750cf51d0692" alt="Resia, a full-stack AI website" width="49%" /></a>

---

## Skills

- **On-device:** ExecuTorch · MLX · Metal · XNNPACK · CUDA · TensorRT · Triton · ONNX · TFLite · quantization
- **Agents and APIs:** tool calling · MCP · realtime voice · LiveKit · LiteLLM · LlamaIndex · LangChain · vLLM · PyTorch
- **Languages and infra:** Python · C++ · Swift · Kotlin · TypeScript · AWS · Docker · Airflow

<sub>Views are my own.</sub>
