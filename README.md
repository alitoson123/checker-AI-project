# Checkers AI

Building blocks for a checkers-playing AI in Python. University team project.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## What the code contains

[`checker_AI.py`](checker_AI.py) uses the [`imparaai-checkers`](https://pypi.org/project/imparaai-checkers/) package for the rules and adds:

- **Game tree nodes** that hold a position, its parent, its move and its children
- **Position hashing and a transposition table**, to store scores of positions already evaluated
- **An evaluation function** that scores a regular piece as 1 and a king as 1.4, with large values for a win or loss
- **A quiet-position check** that detects whether the last move was a capture
- **A text board printer** for debugging

## Status

The file does not yet include the move search or the `getAllChildBoards` helper that the nodes rely on, so it cannot play a full game by itself.

## Requirements

```bash
pip install imparaai-checkers numpy
```

## Credits

A team project. This repository is a fork; see the commit history for each member's work.
