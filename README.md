# Reach Agent – Minimal LLM Agent (Single File)

## Overview

Reach Agent is a minimal AI assistant built using the OpenAI API and Python.

This project demonstrates:

- Basic LLM integration using `chat.completions.create`
- Custom system prompting
- CLI-based interaction loop
- Environment variable handling for API security

Currently, the agent responds directly to user queries.
Tool parsing and execution layers are not yet implemented.

---

## How It Works

### 1. System Prompt

A custom system prompt defines the behavior of the agent.

The model is instructed to act as a structured assistant.

---

### 2. LLM Response

User input is sent to the OpenAI API using:

- `chat.completions.create`
- A defined model (e.g., `gpt-4o-mini`)
- Temperature control

The model returns a text response, which is printed in the terminal.

---

## Project Structure

reach-agent/
│
├── main.py
├── requirements.txt
├── .env.example

└── README.md


<img width="859" height="136" alt="image" src="https://github.com/user-attachments/assets/52c94131-0da8-4cb2-a6c0-da21114402db" />
<img width="842" height="314" alt="image" src="https://github.com/user-attachments/assets/957a5dd0-e1a9-40f1-9fbc-2504d05f78b9" />
