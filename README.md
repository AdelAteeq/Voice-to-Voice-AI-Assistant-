# Voice-to-Voice AI Assistant

**Domain:** Applied AI · **Status:** File-based prototype

A Python application that converts recorded speech to text, generates an AI response and saves it as synthesized audio.

## Technologies

Python · OpenAI Whisper · Cohere · gTTS · FFmpeg · python-dotenv

## Architecture

```text
audio/input.wav → Whisper → Text → Cohere → Response → gTTS → audio/output.mp3
```

The response module uses Cohere's `command-a-03-2025` model. Speech synthesis is configured for English.

## Repository Contents

| File | Purpose |
| --- | --- |
| [app.py](app.py) | Pipeline orchestration |
| [src/speech_to_text.py](src/speech_to_text.py) | Speech recognition |
| [src/llm.py](src/llm.py) | Cohere response generation |
| [src/text_to_speech.py](src/text_to_speech.py) | Audio synthesis |
| [requirements.txt](requirements.txt) | Pinned dependencies |

## Getting Started

Use Python 3.13 (the documented development version), FFmpeg on PATH and a valid Cohere API key.

```bash
git clone https://github.com/AdelAteeq/Voice-to-Voice-AI-Assistant-.git
cd Voice-to-Voice-AI-Assistant-
python -m venv .venv
```

Activate the virtual environment, then run:

```bash
pip install -r requirements.txt
ffmpeg -version
```

Create a local `.env` file:

```dotenv
COHERE_API_KEY=your_api_key_here
```

Place an audio recording at `audio/input.wav`, then:

```bash
python app.py
```

The application prints the transcription and response and is designed to save synthesized speech at `audio/output.mp3`.

## Results & Validation

The repository contains the three pipeline modules and a sample audio input. No benchmark, automated end-to-end test or current dependency compatibility verification is provided here.

## Limitations & Next Steps

- This is a file-based workflow, not a live streaming voice assistant.
- Cohere and gTTS require network access; API availability may change.
- Add error handling, multilingual synthesis and repeatable end-to-end tests.
- Never commit API keys or sensitive audio. Review external-service data handling before processing private recordings.

## Author

[Adel Bin Ateeq](https://github.com/AdelAteeq)
