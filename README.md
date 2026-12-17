# llm-from-scratch

Training a GPT-style language model from random weights on a single RTX 4090, written by hand to understand every piece.

## Recipes followed

This project follows published recipes on purpose, and credits them:

- Andrej Karpathy, *Neural Networks: Zero to Hero* (micrograd, makemore, "Let's build GPT")
- [nanoGPT](https://github.com/karpathy/nanoGPT) and [build-nanogpt](https://github.com/karpathy/build-nanogpt) (the GPT-2 124M reproduction)
- [nanochat](https://github.com/karpathy/nanochat) (instruction tuning)

## Plan

1. **Foundations:** backprop by hand, a character-level model, a small GPT.
2. **Setup check:** a character-level GPT on Shakespeare, on one 4090.
3. **GPT-2 small (124M) from scratch** on ~10B tokens of FineWeb-Edu, scored on HellaSwag against OpenAI's GPT-2.
4. **Instruction-tune** that model so it can follow a prompt.
5. **An original experiment** beyond the recipes, with a write-up.

Progress and results get added here as each stage lands.
