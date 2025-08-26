# LLM Agent Proof-of-Concept

Browser-based LLM agent with multi-tool reasoning capabilities.

## Features
- 🔍 Google Search integration (via DuckDuckGo API)
- 🧠 AI Pipe proxy API support
- ⚡ Safe JavaScript code execution
- 💬 OpenAI-compatible tool calling interface

## Setup
1. Clone repository
2. Open `index.html` in browser
3. Enter OpenAI API key
4. Start chatting!

## Usage Examples
- "Search for latest AI developments"
- "Execute: Math.sqrt(144) + 5"
- "Process this text with AI: [your data]"

## Architecture
- Agent loop follows OpenAI function calling pattern
- Tools are modular and easily extensible
- Error handling with Bootstrap alerts
- Minimal code for maximum hackability