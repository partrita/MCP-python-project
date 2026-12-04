# MCP-python-project

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![License](https://img.shields.io/github/license/partrita/MCP-python-project.svg)](https://github.com/partrita/MCP-python-project/blob/main/LICENSE)

MCP to your python project

# How to use

## Install dependancy

```bash
brew install node
brew install uv
```

```bash
uv sync
uv run mcp dev server.py

# Add dependencies
uv run mcp dev server.py --with pandas --with numpy

# Mount local code
uv run mcp dev server.py --with-editable .
```
