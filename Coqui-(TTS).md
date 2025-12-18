The Text-to-Speech (TTS) component acts similarly to the STT component; however, instead of converting audio to text, it converts text produced by the LLM into audio. The system uses Coqui TTS for speech synthesis. For further information, refer to the [Coqui TTS repository](https://github.com/coqui-ai/TTS).

The TTS script can be found in ``tts.py`` inside the TTS folder and runs in its own dedicated Docker container.

### Model
The model is defined on line 22. Currently, the ``xtts_v2`` model is used, but this can be changed depending on system requirements. Refer to the Coqui TTS repository for a list of available models and update the model parameters on line 22 as shown below:

```
tts = TTS("tts_models/multilingual/multi-dataset/xtts_v2").to(device)
```

### Endpoint
The model is called by the Manager through the speech endpoint. It receives a text string along with a scenario value (integer). The text is converted into audio, which is then encoded into base64 format. This encoded audio string is returned to the Manager and later forwarded to the frontend. The scenario integer is used to determine the level and style of speech output.

### GPU Support
Similar to the STT component, a CUDA-based Docker image is used to allow Coqui TTS to utilize GPU acceleration. If a GPU is not available, the model can also run on the CPU. However, if CPU usage is intended as a permanent solution, it is recommended to switch to a Python based docker image.

### Speech
The speech output can be adjusted dynamically. The backend sets a number of parameters based on the scenario number, including voice selection and speech tempo, which is controlled through the voice_speed variable.

Coqui TTS is multilingual and supports multiple languages. For this project, Dutch is predefined in the model parameters. If required, the language, voice, and speed can be modified where the model is called (line 56):

```
   tts.tts_to_file(text=text, speaker=speaker, language="nl", file_path=tmp_path, speed=0.9)
```

Refer to the [Coqui TTS repository](https://github.com/coqui-ai/TTS) to see a list of languages that coqui-tts supports.

#### Voices
Voices are predefined strings provided by Coqui TTS for ease of use. The full list of available voices is shown below.
```
[
  "Zofija Kendrick",
  "Royston Min",
  "Henriette Usha",
  "Tammy Grit",
  "Craig Gutsy",
  "Sofia Hellen",
  "Narelle Moon",
  "Ige Behringer",
  "Kumar Dahl",
  "Ferran Simen",
  "Badr Odhiambo",
  "Wulf Carlevaro",
  "Annmarie Nele",
  "Maja Ruoho",
  "Luis Moray",
  "Uta Obando",
  "Kazuhiko Atallah",
  "Xavier Hayasaka",
  "Barbora MacLean",
  "Tanja Adelina",
  "Abrahan Mack",
  "Alexandra Hisakawa",
  "Marcos Rudaski",
  "Daisy Studious",
  "Damjan Chapman",
  "Nova Hogarth",
  "Filip Traverse",
  "Adde Michal",
  "Dionisio Schuyler",
  "Ludvig Milivoj",
  "Rosemary Okafor",
  "Andrew Chipper",
  "Damien Black",
  "Tammie Ema",
  "Suad Qasim",
  "Viktor Menelaos",
  "Alma María",
  "Alison Dietlinde",
  "Viktor Eka",
  "Lilya Stainthorpe",
  "Zacharie Aimilios",
  "Eugenio Mataracı",
  "Camilla Holmström",
  "Lidiya Szekeres",
  "Gilberto Mathias",
  "Gitta Nikolina",
  "Gracie Wise",
  "Claribel Dervla",
  "Chandra MacFarland",
  "Szofi Granger",
  "Asya Anara",
  "Torcull Diarmuid",
  "Ilkin Urbano",
  "Aaron Dreschner",
  "Vjollca Johnnie",
  "Brenda Stern",
  "Ana Florence",
  "Baldur Sanjin"
]
```