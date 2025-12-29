## 📜 Script Engine
A Python-based Visual Novel Interpreter inspired by Honkai: Star Rail.

Status: Active Development (Proof of Concept) License: MIT (Code) / Fan Content (Assets)

# 📜 Project Overview
The Script Engine is a custom-built script interpreter designed to decouple game logic from narrative content. Instead of hardcoding dialogue in Python, the engine parses a specialized Domain Specific Language (DSL) to drive a rich, multimedia visual novel experience.

This project serves as a technical demonstration of Data-Driven Architecture, File I/O Parsing, and UI State Management using Python.

# 🛠️ Tech Stack
Core Logic: Python 3.10+

GUI Framework: CustomTkinter (Modern, High-DPI support)

Image Processing: Pillow (PIL) for real-time asset manipulation

Audio Engine: Pygame Mixer

# 🧩 Core Features (PRD)
1. The Script Parser
A robust interpreter that reads script.txt files line-by-line, converting raw text into executable game actions. It handles:

Tokenization: Identifying Command vs. Dialogue.

Asset Loading: Dynamically loading/unloading images to optimize memory.

Flow Control: Waiting for user input vs. automated cinematic timing.

2. Custom Syntax (DSL)
The engine utilizes a strict "Console Command" syntax for rapid scripting:

3. Visual & Audio Systems
Layered Rendering: Supports Backgrounds, Character Sprites (Transparent PNGs), and UI Overlays.

Cinematic Effects: Screen shake, flash, and fade transitions.

Audio Mixer: Independent channels for Background Music (looping) and SFX (one-shot).

## ⚠️ Disclaimer
- This is a fan-made project. All art, music, and characters featured in demos belong to Hoyoverse / Cognosphere. This project is not affiliated with or endorsed by Hoyoverse.
