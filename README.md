# onezion-turix

Computer Use Agent (CUA) skill for OpenClaw/WorkBuddy, based on [TuriX-CUA](https://github.com/TurixAI/TuriX-CUA).

## Overview

TuriX acts as the "eyes and hands" for your AI assistant. While OpenClaw is great at terminal and file operations, TuriX allows it to:
- Open and navigate GUI applications (Spotify, Chrome, System Settings, etc.)
- Click buttons and interact with complex UIs
- Perform multi-step visual workflows

## Prerequisites

- macOS 15+
- Python 3.12 + Conda
- TuriX-CUA cloned at `~/TuriX-CUA`
- API key for your chosen LLM provider configured in `~/TuriX-CUA/examples/config.json`

## Installation

### 1. Install TuriX Core

```bash
cd ~
git clone https://github.com/TurixAI/TuriX-CUA.git
cd TuriX-CUA
conda create -n turix_env python=3.12
conda activate turix_env
pip install -r requirements.txt
```

### 2. Configure API

Edit `~/TuriX-CUA/examples/config.json` to set your LLM provider and API key.

### 3. macOS Permissions

**Screen Recording:**
System Settings > Privacy & Security > Screen Recording
- Add: Terminal, VS Code, Node.js binary

**Accessibility:**
System Settings > Privacy & Security > Accessibility
- Add: Terminal, VS Code, python3

### 4. Install Skill

```bash
npx skills add onezion12344/onezion-turix -g -y
```

## Usage

Just ask your AI assistant to perform visual desktop tasks:

> "Open Safari and search for AI news"
> "Open System Settings and switch to Dark Mode"
> "Open Finder, create a new folder called Project X"

## Force Stop

Press `Cmd+Shift+2` to immediately stop the agent.

## License

MIT
