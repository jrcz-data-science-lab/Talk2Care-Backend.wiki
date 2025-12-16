The manager acts as the orchestrator of the backend. It recieves inputs from the frontend and depending on the input it will act out one of the two workflows specified these workflows are important as it determines the order how the components are called. The idea is also that all complex code is handled in the manager in order too keep the components as modular and possible in order to easily replace them.

The manager is dockerized and works from its own container in the network. ``Dockerfile``, ``requirements.txt`` and ``entrypoint.sh`` are files used to build the container. The ``prompts`` directory holds all the instructions list for the models to play out scenarios. ``app.py`` is the centre point of the component and is where the script starts. The remaining files are functions that are called by app.py

### Overview of the Manager Directory
```
Manager
- prompts
- dockerfile
- app.y
- config.py
- db_utils.py
- emailsender.py
- entrypoint.sh
- feedback_formatter
- gordon_patterns.py
- requirement.txt
- speech_analysis
- sqlite.py
- user_management.py
```

### Prompts Directory
The prompts directory contains the instruction prompts used by the language models. All prompts are stored as ``.txt`` files and follow a strict naming convention so they can be loaded dynamically by the application.

**Each scenario consists of two prompt files:**
- ``conversation<0>.txt`` – defines the character for scenario 0
- ``feedback<0>.txt`` – defines how the model should asses scenario 0

When creating a new scenario, choose a scenario number that is not already in use and ensure that both files exist. The system relies on this numbering convention to correctly match conversation workflows with their corresponding feedback workflows.