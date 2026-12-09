# Archphysio: AI Booking Assistant for a Physiotherapy Clinic

A web chat app where patients manage their physiotherapy appointments by chatting in plain English. It is the refactored, AI-powered version of my [Physio App](https://github.com/Emmanuelarchie/PhysioClinic).

This project adapts the open-source Vaadin **java-ai-playground** demo (originally a flight-booking assistant) into a physiotherapy clinic assistant, with its own clinic persona, patient and booking data, and terms of service.

## What it does

- **Chat UI:** patients talk to "Archphysio" in a web chat; replies stream in real time.
- **Look up, change and cancel bookings:** the assistant calls booking functions, but only after confirming the booking number and the patient's first and last name.
- **Policy-aware answers (RAG):** the clinic's terms of service are embedded and retrieved, so answers about fees, changes and refunds follow the real policy.
- **Rules enforced in code:** bookings cannot be changed within 24 hours, or cancelled within 48 hours, of the appointment.
- **Conversation memory:** the assistant remembers earlier messages in the chat, so patients don't repeat themselves.

## How it works

```
Patient chat UI (React/TypeScript, Vaadin Hilla)
        │  messages / streamed replies
        ▼
AI assistant (Spring Boot + LangChain4j, OpenAI GPT-4 Turbo)
        ├──► Clinic terms of service (embeddings, retrieval)
        └──► Booking tools: look up · change date · cancel
                    │
                    ▼
            ClinicService (patients, bookings, 24h/48h rules)
```

## Tech stack

- Java, Spring Boot
- LangChain4j (AI services, tools/function calling, embeddings, chat memory)
- OpenAI GPT-4 Turbo (streaming)
- Vaadin Hilla with React and TypeScript

## Project structure

```
java-ai-playground/src/main/
├── Java/org/vaadin/marcus/
│   ├── langchain4j/   # assistant, tools, config, terms-of-service ingestion
│   ├── service/       # ClinicService and booking rules
│   ├── data/          # Customer, Booking, BookingData
│   └── client/        # endpoints used by the chat UI
├── frontend/          # React chat UI
└── resources/         # terms-of-service.txt, application.properties
```

## API key

The assistant needs an OpenAI API key. Supply it through an environment variable rather than committing it to the repository, for example:

```bash
export LANGCHAIN4J_OPEN_AI_STREAMING_CHAT_MODEL_API_KEY=your-key
export LANGCHAIN4J_OPEN_AI_EMBEDDING_MODEL_API_KEY=your-key
```

## Credits

Based on the open-source [java-ai-playground](https://github.com/marcushellberg/java-ai-playground) demo by Marcus Hellberg (Vaadin).
