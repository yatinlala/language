# lala

## Overview

`lala` is a toy programming language. The goal is to play around with software
testing, programming language and compiler design, and Rust.

I have borrowed portions of my code from my college coursework. This repo is a stub till I gain permission to distribute the source, or rewrite the copied sections.

I plan to produce 3 implementations:
- `interpreter/`: fully hand-written and unoptimized
- `compiler/`: written w/ LLM assistance; I review and understand every diff
- `llm-compiler/`: fully "clean room" vibed; the LLM can fuzz its compiler
  against the interpreter oracle
