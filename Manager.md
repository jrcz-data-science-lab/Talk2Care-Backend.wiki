The Manager acts as the orchestrator of the backend. It receives inputs from the frontend and, depending on the input, executes one of two workflows. These workflows are important because they determine the order in which components are called. The design also ensures that all complex code is handled in the manager, keeping the individual components as modular as possible and allowing them to be easily replaced if needed.

- **Conversation workflow** handles real-time AI responses to student audio.
- **Feedback workflow** assesses the conversation and generates feedback which includes speech metrics and communication pattern analysis.

### Directory Overview
```
- email_utils/ – directory holds all email related files
- prompts/ – holds scenario instructions
- Dockerfile – instructions to build the container
- app.py – main script; starts the server and orchestrates workflows
- config.py – configuration and feature flags
- db_utils.py – database functions for storing and reading conversation
- entrypoint.sh – startup script for container
- feedback_formatter.py – formats raw feedback into student-friendly structure
- gordon_patterns.py – analyzes conversation using Gordon communication patterns
- requirements.txt – lists Python dependencies at build
- speech_analysis.py – speech metrics and performance analysis functions
- sqlite.py – initializes and manages the SQLite database
- user_management.py – user validation and management
```

### Prompts Directory
The prompts directory contains the instruction prompts used by the language models. All prompts are stored as ``.txt`` files and follow a strict naming convention so they can be loaded dynamically by the application.

**Each scenario consists of two prompt files:**
- ``conversation<0>.txt`` – defines the character for scenario 0
- ``feedback<0>.txt`` – defines how the model should asses scenario 0

When creating a new scenario, choose a scenario number that is not already in use and ensure that both files exist. The system relies on this numbering convention to correctly match conversation workflows with their corresponding feedback workflows.

#### Prompting
The prewritten prompts are the first prompts sent to the AI. For files named conversation, the prompt instructs the AI on the context of the scenario and how it should behave during the interaction.

```
/nothink
Scenario: Je bent een patient in een anamense gesprek de student zal het gesprek leiden en je ondervragen.
Behaviour: de student moet het gesprek leiden beantwoord hun vragen en blijf op het onderwerp
Onderstaand volgt de volledige gesprekshistorie:  
{convo}
```

The feedback prompt contains instructions on how the AI should assess the overall conversation. This includes criteria for evaluation, feedback structure, and advice formulation.

```
/nothink
Scenario: Je taak is om een gesprek te beoordelen tussen en patient en de student. 
Behaviour: Gebaseerd op het gesprekhistorie geef punten aan die the student goed deed en slecht deed.
Onderstaand volgt de volledige gesprekshistorie:  
{convo}
```

### Endpoints
The backend communicates with the other components and also defines the workflow through http requests

```
/general – main entry point which is called by the frontend. Generate and feedback are called internally.
/generate – defines the conversation workflow
/feedback – defines the feedback workflow
```

#### General Endpoint
The frontend calls the ``/general`` endpoint and sends the following items in JSON format:

- **username**: string; defines the user to link it to the database for conversation history
- **audio**: string; receives the student’s audio input
- **scenario**: integer; defines the scenario based on the number
- **feedback**: boolean; determines which workflow is being called
- **is_initial_request**: boolean; this will validate the user and not utilize the rest of the backend.

At the end of every interaction, /general returns a JSON that includes:

- **text**: string; response of the backend to the user
- **audio**: string; same as text but converted into audio

Note: ``/generate`` and ``/feedback`` return the same structure; ``/general`` simply forwards it to the frontend.

#### Generate Call
The ``/generate`` endpoint is called internally by ``/general``. It processes the request and executes the conversation workflow. Its purpose is too start a session for a new username if it does not exist in the database. It also stores all interactions in the SQLite database, creating a conversation history.

```
Student sends audio → STT → LLM → TTS → Sent audio/text to Student
```

#### Feedback Call
The ``/feedback`` endpoint concludes the conversation and assesses its history. Before running this call it requires a username and conversation history; ``/generate`` must have been run at least once. This call does not require audio; it only loads the conversation history to assess it

```
Feedback boolean is true → LLM → TTS → Sent response to Student
```

### Database
All data is handled locally through SQLite in the manager. This data is stored in ``chat.db``; the file will be created automatically in the manager folder on startup if it does not exist. Data handling is very minimalistic: we verify if a user exists in the database, and if they do not, a new one is created. The database stores all interactions between the user and the AI, which are assessed at the end of the session. If a session is concluded, the feedback call will automatically delete the user along with their conversation history at the end of the process.

Files related to database handling are: ``db_utils.py``, ``sqlite.py``, ``user_management.py``

### Email
The email function is called at the end of the feedback call on line 295 in ``app.py``. It summarizes the feedback results and generates an automatic email for the user. It also attaches the results of the conversation in PDF format along with the email. All email-related functionality can be found in the ``email_utils`` directory.

Email functionality is optional and can be disabled, as other functions do not depend on it. However, if used locally, make sure a .env file is present at the root of the project directory that contains a valid email account that the backend can use to send emails from.

#### dotenv example
```
EMAIL
EMAIL_PASSWORD
EMAIL_HOST
EMAIL_PORT
```


