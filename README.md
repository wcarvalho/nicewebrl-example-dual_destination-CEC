# Toy Cooperation Environment

Here, we show how to load trained RL agents to play with human participants in a multi-agent task in the dual-destination environment from [Cross-environment Cooperation Enables Zero-shot Multi-agent Coordination](https://arxiv.org/abs/2504.12714).

**Make sure you have CMake installed**

## Installation

```bash
# Install uv if you haven't already
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync
```

## Running the Example

```bash
uv run python web_app.py
```

This will start a web app where you can play the game with the RL agents. To view how we loaded them in, check out the `experiment.py` file.


