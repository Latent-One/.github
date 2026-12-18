# Latent One

**Finding the latent structure in computational problems.**

AI is making everything that has already been written down available to everyone, which means the advantage now sits with whoever produces observations that don't exist yet, and those only come from running experiments, pushing tools past their usual limits and keeping a careful record of what happens. That's what we work on: building instruments that make experiments cheap and fully recorded, and using AI to read those records from angles we would otherwise miss, recombining ideas and suggesting the next thing to try, while leaving the final word to physics and measurement. We also take seriously that words are only one way to carry information, since a crystal structure, a phonon spectrum or a formation energy holds things a sentence can't, so our tools keep each kind of data in its own form instead of flattening everything into text.

A trained model is one of those kinds of data, and today much of what happens inside it, and between it and the hardware it runs on, goes unrecorded. Mechanistic interpretability, for us, is the practice of recording it: tracing which weights, activations and expert routes produce a given behavior, and testing that explanation by intervening on the model and measuring what changes. This matters most when a model is changed. A fine-tune, a quantization, a steering vector or a single weight edit can quietly alter behavior or move expert routing in a mixture-of-experts model, and a benchmark score alone rarely shows why. So we check whether a model relies on the mechanism a team expects or on a shortcut, an outlier, or a measurement artifact, and we report what the evidence supports and what it does not. The same habit carries down to the hardware, where we follow a single inference request from the serving engine to the gpu kernels that execute it, and into small-model specialization, where we measure what a small model learned after post-training and what it lost. For AI teams, this turns black-box behavior into measurements that can be reproduced, explained and fixed.

## What we have published

- [gpu-observer](https://github.com/Latent-One/gpu-observer): follows one LLM request through a vLLM server, from prompt to scheduler steps, packed gpu rows, CUDA kernel launches and the KV-cache blocks it owns, with every number labeled by how it was obtained.
- [inkling-weight-edit-observability](https://github.com/Latent-One/inkling-weight-edit-observability): one saved weight change in Inkling 2 Mini, traced through expert routing, gpu instructions and memory reads.
- [cross-model-activation-mapping](https://github.com/Latent-One/cross-model-activation-mapping): a controlled study of Plato's Key, testing whether one model's hidden states can predict a fix for a smaller model's answers, with the controls that decide whether a gain is real.
- [Inkling 2 Mini ARC-AGI-2 adapter on Hugging Face](https://huggingface.co/LatentOne/inkling2-mini-arc-C-step800): a LoRA adapter for ARC-AGI-2 with its training data, evaluation splits and writeup.

## Find us

[latentone.ai](https://latentone.ai) · [Hugging Face](https://huggingface.co/LatentOne) · [X @latentone_](https://x.com/latentone_) · Work with us: [latentone.ai/contact](https://latentone.ai/contact/)

We're starting in computation because that's where an experiment costs the least, and the plan is to carry the same habits into a physical lab, with real materials on the bench, real measurements and data that nobody else has, treating every model output as a hypothesis until a stronger check agrees and keeping the failed experiments alongside the successful ones.
