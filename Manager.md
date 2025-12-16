The Manager acts as the orchestrator of the backend. It receives inputs from the frontend and, depending on the input, executes one of two workflows. These workflows are important because they determine the order in which components are called. The design also ensures that all complex code is handled in the manager, keeping the individual components as modular as possible and allowing them to be easily replaced if needed.

- **Conversation workflow** handles real-time AI responses to student audio.
- **Feedback workflow** assesses the conversation and generates feedback including speech metrics and communication pattern analysis.

### Overview of the Manager Directory
```
- prompts/ – holds scenario instructions
- Dockerfile – instructions to build the container
- app.py – main script; starts the server and orchestrates workflows
- config.py – configuration and feature flags
- db_utils.py – database functions for storing and reading conversation
- emailsender.py – handles sending emails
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