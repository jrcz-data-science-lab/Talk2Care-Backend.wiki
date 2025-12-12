The backend consists of 4 key component: A manager, a speech-to-text (STT), a learning machine model (LLM), and a text-to-speech (TTS). These components work together in order to simulate a virtual character that a user can interact with.

* **Speech-to-Text (STT):** Uses a model from faster-whisper to convert user audio into text.
* **Large Language Model (LLM):** Utilizes the Ollama framework to download and run the latest supported LLM used for generating responses.
* **Text-to-Speech (TTS):** Uses Coqui-TTS to convert generated text back into speech.
* **Manager:** The only component that does not use a machine-learning model. It acts as the entry point of the backend and orchestrates communication between STT, LLM, and TTS.

```
|- App
|  |- faster_whisper
|  |- manager
|  |- ollama
|  |- tts
|- README.md
|- client.py
|- docker-compose.yml
```

There is a fifth optional component, client.py, which serves as a placeholder for the frontend. When connected to an external application, ``client.py`` is not required. It exists purely for testing backend functionality and features.