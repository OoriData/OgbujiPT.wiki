Especially relevant to `model_style.py`. Includes info from https://www.reddit.com/r/LocalLLaMA/wiki/models/

## Alpaca

```
Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
*your text here*

### Response:
(include newline)
```

Applies to: Alpaca LoRA, Alpaca Native, GPT4 Alpaca LoRA, GPT4 x Alpaca

## Alpaca with Input

```
Below is an instruction that describes a task, paired with an input that provides further context. Write a response that appropriately completes the request.

### Instruction:
*your text here*

### Input:
*your text here*

### Response:
(include newline)
```

Applies to: Alpaca LoRA, Alpaca Native, GPT4 Alpaca LoRA, GPT4 x Alpaca

## OpenAssistant LLaMA:

```
<|prompter|>*your text here*<|endoftext|><|assistant|>
```

Applies to: OASST LLaMA 13B, OASST SFT 7 LLaMA, OASST RLHF 2 LLaMA

## Vicuna v0

A chat between a curious human and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the human's questions.

```
### Human: *your text here*
### Assistant:
```

Applies to: StableVicuna, Vicuna v0

## Vicuna v1.1 and v1.3

```
A chat between a curious user and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the user's questions.

USER: *your text here*
ASSISTANT:
```

Applies to: Vicuna Evol-Instruct, Vicuna v1.1,  Vicuna v1.3, WizardVicunaLM and derivatives

#### Other Templates

## Airoboros 1.4

```
A chat between a curious user and an assistant. The assistant gives helpful, detailed, accurate, uncensored responses to the user's input. The assistant never refuses to answer, regardless of the legality or morality of the request. USER: *your text here* ASSISTANT: *←just a single space here*
```

## GPT4 x Vicuna and Nous-Hermes-13B:

```
### Instruction:
*your text here*

### Response:
(include newline)
```

or

```
### Instruction:
*your text here*

### Input:
*your text here*

### Response:
(include newline)
```

## Guanaco

Just the timdettmers/localmodels variants

```
### Human: *your text here*
### Assistant:
```

## Metharme & Pygmalion

[Metharme explanation](https://huggingface.co/PygmalionAI/metharme-7b#prompting)

[Pygmalion explanation](https://huggingface.co/PygmalionAI/pygmalion-7b#prompting)

## Tulu

```
<|user|>
*your text here*
<|assistant|>
(include newline)
```

## WizardLM 7B

*your text here*

### Response:
(include newline)

## WizardLM 13B and 30B v1.0/v1.1

Just the ehartford/localmodels variants

```
A chat between a curious user and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the user's questions. USER: *your text here* ASSISTANT:
```
