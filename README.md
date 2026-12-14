# Spring AI Ollama Chat

A small chat app built with Spring Boot and Spring AI that talks to a local LLM through Ollama. No API key and no cloud account needed.

## Features

- REST endpoint to ask the model a question (`GET` and `POST /api/chat/ask`)
- Simple chat page served with Thymeleaf (`/chat`)
- Runs fully offline on a local model (`llama3.2:3b`)

## Tech stack

| Part | Version |
|---|---|
| Java | 17 |
| Spring Boot | 3.5.10 |
| Spring AI | 1.0.0-M5 (Ollama starter) |
| Model | Ollama `llama3.2:3b` |

## Run locally

1. Install [Ollama](https://ollama.com) and pull the model:
   ```
   ollama pull llama3.2:3b
   ```
2. Make sure Ollama is running on `http://localhost:11434`.
3. Start the app:
   ```
   ./mvnw spring-boot:run
   ```
4. Try it:
   - Browser: `http://localhost:8080/chat`
   - API: `http://localhost:8080/api/chat/ask?question=What is Spring AI?`

## Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/`, `/chat` | Chat page |
| GET, POST | `/api/chat/ask` | Sends the question to the model and returns the answer |

## What I learned

- How Spring AI auto-configures a `ChatModel` for Ollama from `application.yaml`
- The request path: controller → service → `ChatClient` → Ollama
