<h1 align="center">Peft Lib - Parameter Efficient Fine Tuning on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Peft Lib - LoRA adapters, model fine tuning, low VRAM training, Windows Python</i></p>

<p align="center"><img src="./assets/cover.png" alt="Peft Lib on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup Assistant</h2>

<p align="center">
  <a href="https://nataliealvarez.github.io/peft-lib/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance NLP consultant who has used Peft Lib for about two years, mostly attaching LoRA adapters to open language models for small business clients. Projects are usually classification, extraction, or tone adjustment on a few thousand rows of client data.

## Opening question

> Q: What does a typical day with Peft Lib look like for you?

Most mornings start by loading a base model and wrapping it with `get_peft_model`, then checking the adapter printout to confirm the trainable parameter count is what I expect. The `peft_model.print_trainable_parameters()` call is the first thing I run on any new job, before touching any data.

## On the workflow

> Q: How do you start a new project?

I pick the task type first: `LoraConfig(task_type="SEQ_CLS")` for classification, causal LM for generation. Then I set `target_modules` explicitly instead of trusting the defaults, because the default list changes between model families and I have been burned by silent no-ops. A two minute check up front saves a wasted training run.

> Q: What do you do in the middle of a session?

I watch the adapter checkpoint folder rather than the console. `save_total_limit` in the training args keeps the disk from filling, and I keep the `adapter_config.json` next to each checkpoint so I can reload the right one without guessing which rank and alpha it used. That file is the real record of the run.

> Q: How do you finish and hand off?

I save the adapter with `save_pretrained`, then test it through `PeftModel.from_pretrained` on the base model from a clean process. If a client wants a single fold of weights, `merge_and_unload` produces a merged model, but I usually ship the adapter separately and document the base model revision it expects.

## Hot takes

| Topic | Hot take |
|---|---|
| Full finetuning | overrated below 10k rows |
| Rank | best kept at defaults |
| Target modules | worth learning early |
| Quantization | q8 plus LoRA is plenty |
| Adapter merging | ship adapters, not merged weights |
​
## Closing question
​
> Q: What would you tell someone starting with Peft Lib today?

Write down the base model name and revision in a file next to the adapter from day one. Adapters are small and easy to lose track of, and a folder of checkpoints with no note on which model they belong to is worthless six months later.

## Notes

Peft Lib is an open source Python library; Windows, PyTorch, Hugging Face and model vendor names are trademarks of their respective owners. This page is an independent write up and is not affiliated with or endorsed by any of them.

<!-- m:e3d26f17f2 -->

