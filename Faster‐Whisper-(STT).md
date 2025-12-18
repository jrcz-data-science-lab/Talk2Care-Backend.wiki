The Speech-to-Text (STT) component is responsible for converting audio into text. Through an HTTP endpoint, it receives base64-encoded audio in string format from the Manager, transcribes it, and returns the result. The STT component is used exclusively by the conversation workflow.

The component consists of a single script, ``faster-whisper.py``, which contains all functionality required to run the service.

### Model
The STT component uses a Whisper-based model defined directly in the code. In the live build, the ``large-v3-turbo model`` is used for optimal performance, but this can be changed by updating the model parameters on line 11.

```
# Change Model Type
model = WhisperModel("large-v3-turbo", compute_type="int8")
```

Refer to the [faster-whisper repository](https://github.com/SYSTRAN/faster-whisper) to find a list of compatible models.

### Endpoint
The ``/transcribe`` endpoint is used solely by the Manager component to call the STT model. It receives a base64-encoded audio string and returns a transcription of the audio as text, along with additional metadata used for downstream processing.

### Decoding
It is important to note that the base64-encoded audio is received as a string and cannot be used directly by the model for transcription. The audio is first decoded and written to a temporary .wav file, which is deleted after processing is complete. The Whisper model then reads the .wav file and transcribes it into text.

### GPU Support
The model uses a Docker-based image with CUDA 12 to utilize the GPU and enhance performance. It is possible to run the model without a GPU, but this is not recommended. If CPU usage is preferred, it is recommended to switch the Docker image to a base Python image, as CUDA will no longer be required.

At the time of writing, faster-whisper supports CUDA 12 and lower.