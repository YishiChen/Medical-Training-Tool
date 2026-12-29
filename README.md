# Medical Training Tool

A prototype that uses LLMs and RAG to write medical simulation scenarios for training staff in low-resource hospitals. Built with a health-tech startup in the Data Science Lab at ETH Zürich, spring 2024.

## How it works

1. The user describes the training: topic, patient, department, equipment and experience level.
2. The LLM writes a short outline of the scenario.
3. For each phase, the tool finds the most relevant sections of national treatment guidelines and adds them to the prompt.
4. The LLM fills in the details: actions, changes in vital signs, references and debriefing questions.
5. Each response is checked for the right structure and retried if it fails.

## Evaluation

Medical professionals reviewed the scenarios, and we improved the tool based on their feedback. A review form in the app scores each scenario on learning goals, guidelines, expected actions, vital signs and usefulness for training.

## Status

This is an early prototype and not for clinical use. It relies on the OpenAI Assistants API, which has since been shut down, so it needs an update before it will run.
