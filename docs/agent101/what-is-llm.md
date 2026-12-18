# What is an LLM?

A **large language model** (LLM) is a neural network, concretely a
[Transformer](https://jalammar.github.io/illustrated-transformer/) model, trained
on large amounts of text (and sometimes images, and videos) to incrementally predict the next piece of text given an input. ChatGPT, Claude,
Gemini, Llama and Qwen are only some of the famous examples of the latest flavors of LLMs. 

This page gives a short map of the concepts you will meet when you use LLMs in research software, with
links to deeper material. If you are more interested in the fundamentals behind these technologies, a hands-on introduction using Python is available in this 
[Carpentries lesson](https://carpentries-incubator.github.io/Natural-language-processing/index.html).

## How an LLM generates text

An LLM reads text as **tokens**: words or pieces of words (if it is multimodal tokens can also be pieces of images). Given all the
tokens so far (the *context*), it gives a probability to every possible next
token, picks one, adds it to the context and repeats. The **context window**
is the maximum number of tokens the model can look at at once: your prompt,
any documents you add, and the answer.

!!! info "Multimodal Language Models"

    Some LLMs are **multimodal**: besides text, they can take other kinds of
    input such as images, audio or video. A popular example are **vision
    language models** (VLMs), which take an image together with a text prompt
    and answer in text, for example to describe a photo, read a scanned
    document or answer questions about a chart. A typical VLM uses an *image
    encoder* to turn the image into a sequence of vectors that the language
    model reads like extra tokens, so both images and text tokens are *the context*. 
    
    In this document, we will focus on text to keep it simple, but most of the content also applies to multimodal models.
    If you are interested in multimodality, the Hugging Face blogpost [Vision Language Models (Better, faster, stronger)](https://huggingface.co/blog/vlms-2025) gives a good overview of this topic.

Initially, LLMs always predicted the most probable next token, this however resulted in boring and not very useful strings. Nowadays, they use different **generation settings** to control and stimulate variations that enrich the results obtained. Some of the most commont settings are:

- **Temperature:** determines how random the choice is, by modifying the original distribution. At 0 the model picks the most probable token. The higher the value the more the answers will vary. Up to a temperature of 1 variation tends to be interesting and have little effect on task performance. With values above 1, expect quality to drop considerably.
- **Top-k and top-p:** limit the choices the model has to pick from. The *k* most probable tokens cuts the list regardless of the distribution shape; on the other hand, top-p allows to choose from those tokens whose probabilities add up to *p* (for example 0.9). This cuts off flexibly the unlikely tokens.
- **Maximum tokens:** the most total tokens the model may output. The answer is cut off at this limit.
Models are nowadays trained to adjust the kind of answers given this constraint so is not mere output truncation but a measure of verbosity in the output.
- **Seed:** fixes the random choices, so that the same prompt and settings
  often give the same answer again. 

Knowing your generation settings is important. Because of this expected *controlled randomness*, the same prompts can (and most likely will) give different answers each time. More importantly, users don't always have access to all the model's parameters, especially with closed models. This makes it hard to replicate results.



To know more: You can use [Tiktokenizer](https://tiktokenizer.vercel.app/) to see how a text is split
into tokens. You can read more about generation strategies in this [Hugging Face blogpost](https://huggingface.co/blog/how-to-generate), and see many more hands-on examples in the [Hugging Face LLM course](https://huggingface.co/learn/llm-course/chapter1/1),

## Open and proprietary models

"Open" can mean different things. BEfore choosing a model, you will want to see what a model actually shares:

- **Proprietary** (GPT, Claude, Gemini): you can only use the model through
  the company's app or API. The weights, the training data and often the
  details of the training are not public.
- **Open weights** (Llama, Gemma, Qwen, gpt-oss): you can download the
  trained model and run it yourself, but the training data and code are
  usually not public. Read the license: some limit commercial use or the
  number of users. Beware that many people confuse this with open source.
- **Open source** (for example [OLMo](https://allenai.org/olmo)): weights,
  training data and training code are all public, so others can study and
  reproduce the model. Few models are fully open.

For research, openness affects reproducibility (a proprietary model can
change or disappear), privacy (where your data goes) and what you are
allowed to do with the output.

To know more: visit the [Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition)
and [Open LLM models](open-llm-models.md).

## Local, remote and the harness

You can **run a model locally**, on your laptop or your own server, with
tools such as [vLLM](https://github.com/vllm-project/vllm), 
[llama.cpp](https://github.com/ggml-org/llama.cpp), 
and [Ollama](https://github.com/ollama/ollama). 
Your data stays on your machine and there is no cost per question, 
but your hardware limits
the size of the model, and smaller models make more mistakes. You can also
**call a model remotely through an API**, there are several cloud providers of open weight models. 
This gives you access to the largest models without any hardware, 
but you pay per token and your data still goes to a provider.

### Quantization

To fit on smaller hardware, models are often **quantized**: their weights
are stored with fewer bits, for example 4 instead of 16. An 8B model then
needs about 4–5 GB of memory instead of 16 GB, at the cost of some
accuracy. To
know more: [A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization)
explains how it works, and the Hugging Face
[quantization overview](https://huggingface.co/docs/transformers/main/quantization/overview)
helps you compare the quantization methods.

### Harness

The LLM alone is only a token generator. To let it read files, run commands or
search the web, a program around it, the **harness**, manages this. It sends the prompts,
runs the tools the model asks for, and feeds the results back. The same
model can work very differently in different harnesses, and often picking the right harness is as important as picking the right model.

To know more: [LLM inference engines](llm-inference-engines.md), and
[What is a harness?](what-is-harness.md).

## Ways to use an LLM in research

### Common use cases

- **As a coding agent:** the LLM writes and runs code for you inside a
  harness. For more information of this look at [What is an AI agent?](what-is-AI-agent.md)
- **As a model for a task:** the LLM classifies, extracts, annotates or
  summarizes text. Treat it like any other machine learning model: test it
  on data with known answers and measure how much you can trust it.
- **As a reading and writing assistant:** the LLM helps you search and
  summarize literature, draft and edit text, or translate. You remain
  responsible for checking facts and references.
- **To read your own sources:** a multimodal model can transcribe scanned or
handwritten documents and describe images. Check a sample of the output
by hand, as models can misread and invent text.

### Domain-specific use and Fine-tuning

Whatever the use, the model often needs and benefits from your own knowledge and data. There
are three main **ways to bring in your data**, from least to most effort:

- **Prompting:** you define the instructions, and often a few explicit examples of expected outputs, in
  the prompt. The model is not changed.
- **RAG:** you give the LLM relevant pieces of your own documents to answer custom queries, without training it. See [RAG](rag.md).
- **Fine-tuning:** you train an open-weights model further on your own
  examples. This helps when prompting and RAG are not enough, but needs
  labeled data and a GPU.

To know more: the Carpentries lesson has an example of
[prompting an LLM for sentiment analysis](https://carpentries-incubator.github.io/Natural-language-processing/05-LargeLanguageModels.html),
and the Hugging Face course a chapter on
[fine-tuning](https://huggingface.co/learn/llm-course/chapter11/1).


## Encoders and Decoders

The original Transformer had two parts: an **encoder** that reads a
sentence in one language, and a **decoder** that writes a translation of it. Most models today
use only one of the two parts, so it is important to distinguish them.

An **encoder** (such as [BERT](https://aclanthology.org/N19-1423.pdf)) reads the whole text at once: every word can
look at all the other words, before and after it. It gives a vector for
each token in its context, and these can be combined into one vector for
the whole text, an **embedding**. Embedding models (such as
[Cohere Embed](https://docs.cohere.com/docs/cohere-embed)) are mostly encoders: they do not generate
text, but give texts with similar meaning similar vectors. They are the
basis of semantic search.

A **decoder** writes text one token at a time. Every token can only look at
the tokens before it, because the next ones do not exist yet. A decoder
trained only to predict the next token is a **base model** (e.g. [GPT-3](https://proceedings.neurips.cc/paper/2020/file/1457c0d6bfcb4967418bfb8ac142f64a-Paper.pdf)):
it continues text, but does not follow instructions well. All current chat models
are decoders at their core, with more training on top.

To know more: our Carpentries lesson
[Transformers: BERT and Beyond](https://carpentries-incubator.github.io/Natural-language-processing/04-transformers.html) shows the linguistic ideas behind an encoder;
Jay Alammar's
[Illustrated BERT](https://jalammar.github.io/illustrated-bert/) (encoder)
and [Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/)
(decoder) are friendly resources to understand them better.

## How LLMs are trained

Most names for kinds of LLMs come from how far along these training stages
a model went. If you want, you can train your own specific models for any stage, depending on your needs. Each stage starts from the model of the stage before:

- **Empty model:** a network, for example a Transformer, with random
  weights.
- **Pre-training:** the model reads huge amounts of raw text and learns to
  predict the next token: `P(token | context)`. By far the most expensive
  stage. Result: a **base model** (GPT-3, Llama).
- **Fine-tuning** (optional): more training on domain data (code, legal, medical) or a task (translation, programming, named entity recognition). This
  shifts the model towards your use case. Result: a **domain-specific** or
  **fine-tuned model**.
- **Instructions (SFT):** the *supervised fine-tuning* trains on pairs of instructions
  and good answers, to maximize `P(answer | instruction)`. The goal is that the model can follow
  requests and keep a conversation flow. [T0](https://arxiv.org/pdf/2110.08207) was the first open model of this kind; later [InstructGPT](https://openai.com/index/instruction-following/) became the most popular. Result: an **instruct model** 
- **Alignment (RLHF or DPO):** the model learns which answers people prefer, hence the name
  *Reinforcement Learning from Human Feedback (RLHF)*. Here the goal is
  that the model's answers are useful, truthful and safe. *Direct Preference
  Optimization* (DPO) is a common, simpler method. [Llama 2](https://arxiv.org/pdf/2307.09288) was the first open weights model and [ChatGPT](https://openai.com/index/chatgpt/) (launched as gpt-3.5-turbo in 2022) also belongs to this stage, see also [OLMo2](https://docs.allenai.org/release_notes/olmo-release-notes) a fully open source version. The result is an **aligned model**.
- **Reasoning (for example GRPO):** the model writes thinking tokens
  between `<think>` and `</think>` and gets a reward when the final answer is
  correct. *Group Relative Policy Optimization* (GRPO) is the popular training method behind
  [DeepSeek-R1](https://arxiv.org/pdf/2501.12948). Result: a **thinking model**.
- **Agentic behavior:** the model is trained in a loop with an environment
  (a sandbox with tools and a task): state → action → reward → next state.
  It learns to call tools, such as a web search or running code, in a
  structured format like JSON that the harness can read. Libraries such as
  [TRL](https://huggingface.co/docs/trl/index) and
  [OpenEnv](https://github.com/meta-pytorch/OpenEnv) support this. [Olmo3](https://huggingface.co/allenai/Olmo-3-32B-Think) is a fully open source model or [Command A](https://huggingface.co/CohereLabs/command-a-reasoning-08-2025), which is open weights. Result:
  an **agentic model**, ready to be used in a harness.

These are not strict categories: a current chat model is usually an
instruct, aligned and often thinking and agentic model at once.

!!! info "Fine-tuning on a budget: PEFT, LoRA and QLoRA"

    Training all the weights of a large model needs several large GPUs.
    **Parameter-efficient fine-tuning** (PEFT) freezes the original model
    and trains only a few extra weights. The most popular method, [LoRA](https://arxiv.org/abs/2106.09685),
    adds small *adapter* matrices to some layers. The result is a
    small file that you load on top of the base model. 
    
     **QLoRA**, the [quantized](#local-remote-and-the-harness) version also stores
    the frozen model in 4-bit numbers instead of 16-bit. Outside large labs,
    this is still the usual way to fine-tune open models. To know more: the
    Hugging Face blogposts on [PEFT](https://huggingface.co/blog/peft) and
    [QLoRA](https://huggingface.co/blog/4bit-transformers-bitsandbytes).

To know more: this section is based on Sergio Paniego's (Hugging Face) talk
[Fine-tuning LLMs with TRL + OpenEnv](https://github.com/sergiopaniego/talks/blob/main/fine_tuning_with_trl_openenv_unileon/Fine-tuning%20LLMs%20with%20TRL%20%2B%20OpenEnv.pdf).
The original papers are [InstructGPT](https://arxiv.org/abs/2203.02155)
(SFT and RLHF), [DPO](https://arxiv.org/abs/2305.18290),
[GRPO](https://arxiv.org/abs/2402.03300) and
[DeepSeek-R1](https://arxiv.org/abs/2501.12948).

## Reasoning LLM

A **reasoning model** is an LLM that writes out intermediate steps, a
*reasoning trace*, before it gives the final answer. The name does not mean
that the model reasons like a human. It still predicts one token at a time,
but it has learned that writing out the steps first leads to better answers
on hard problems. Most current LLMs are reasoning models, or have a
reasoning mode.

### How does it work?

Reasoning models are usually trained with *reinforcement learning with
verifiable rewards* (RLVR). The model gets problems whose answer a program
can check, for example a math problem or a coding task with unit tests. It
gets a reward of 1 for a correct answer and 0 for a wrong one. The steps
themselves are not graded. Still, with this training alone, models learn to
explain their steps, go back, and correct their own mistakes
([DeepSeek-R1](https://arxiv.org/abs/2501.12948)).

The trace is placed between markers such as `<think>` and `</think>`. The
markers do not give the model its reasoning ability. They only show where
the trace ends, so that an application can hide it and show only the
answer. Hidden or not, the model writes these extra tokens, so you wait and
pay for them. Using more compute at answer time like this is called
*inference-time scaling*.

### What is reasoning effort?

**Reasoning effort** controls how long the model thinks before it answers.
More effort means more thinking tokens. The answer is often better, but
slower and more expensive. Models offer this in different ways:

- **On or off:** some models, such as Qwen3, can switch thinking off, for
  example with `/no_think` in the prompt. In Ollama, `think=False` does the
  same.
- **Effort levels:** gpt-oss reads a line in the system prompt:
  `Reasoning effort: low`, `medium` or `high`. Chat apps and coding agents
  often show these levels as a menu.
- **Token budget:** the model stops thinking after a fixed number of
  tokens.

Models learn these levels during training, for example by getting a larger
penalty for each token at low effort.

### When to use what kind of reasoning?

There is no fixed rule, but a good starting point is:

- **No or low reasoning** when the answer is already in the prompt or needs
  no steps: summarizing, translating, extracting fields, classifying,
  answering from retrieved text (RAG), or chatting.
- **Medium or high reasoning** when the task has many steps and one mistake
  breaks the result: math, finding a bug, planning, or an agent that decides
  its next action over many tool calls.

To know more: this section summarizes ideas from [Understanding Reasoning LLMs](https://magazine.sebastianraschka.com/p/understanding-reasoning-llms) and
[A Visual Guide to Reasoning LLMs](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-reasoning-llms), both of them explain this topic more extensively.

## Drawbacks and biases

- **Hallucinations:** the model writes the most *probable* text, not the
  most *true* one. When it does not know, it still answers with the same
  confidence, and can invent facts, references or URLs.
- **Non-determinism:** the same prompt can give different answers, which
  makes results hard to reproduce. Save the model version, dates, hardware, settings and
  prompts you used.
- **Intrinsic Biases:** the model repeats the biases in its training data, for
  example gender stereotypes about jobs, and works considerably better for English and
  Western topics than for other cultures and languages.
- **Outdated knowledge:** the model knows nothing after its training
  *cutoff date* and nothing about your private data, or the latest scientific findings, unless you give it in
  the prompt (see [RAG](rag.md)).
- **Long contexts:** accuracy drops when the prompt gets very long, even
  within the context window.
- **Cost and energy:** training and running large models uses a lot of
  energy. Generating text costs far more energy than tasks such as
  classification, and larger models cost more. The goal should be to solve
  the task with the simplest tool that works, in the spirit of
  [Occam's razor](https://plato.stanford.edu/entries/simplicity/): if a
  smaller model, a classic machine learning model or a few lines of code
  can do the job, use that. Don't use a shotgun to kill a fly.

Bias is not a bug that the next model version will fix.
It is a direct consequence of what an LLM is: a model trained to reproduce the patterns in human text. See [Resnik (2025)](https://doi.org/10.1162/coli_a_00558) for a long discussion on this topic. Here is an example from there:
Take the word "nurse". That a nurse works in healthcare is part of its
meaning. That nurses often wear blue at work is a harmless pattern. That
nurses are usually women is a stereotype. In the text the model learns from,
all three are just associations, and the model has no way to tell them
apart. Alignment (RLHF) teaches the model to avoid clearly offensive
answers, but the associations stay inside the model.
[Hofmann et al. (2024)](https://www.nature.com/articles/s41586-024-07856-5)
found that models that speak positively about African Americans when asked
directly still judge speakers of African American English more negatively.
For your research, this means you should always test for bias in your own task,
for example by changing only the names or genders in your prompts and
comparing the answers.

To know more: the
[drawbacks and biases](https://carpentries-incubator.github.io/Natural-language-processing/05-LargeLanguageModels.html#drawbacks-and-biases-with-llms)
in the Carpentries lesson with examples, the
[key limitations](https://southampton-rsg-training.github.io/ai-fundamentals-for-researchers/4-large-language-models.html#what-llms-cannot-do-key-limitations)
in the Southampton course,
[a survey on hallucination](https://arxiv.org/abs/2311.05232), and
[On the Dangers of Stochastic Parrots](https://doi.org/10.1145/3442188.3445922).
