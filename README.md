# AI Medical RAG Assistant 🩺

An intelligent medical assistance system powered by **Retrieval-Augmented Generation (RAG)**, **n8n**, and **Telegram**. The system enables patients to interact with an AI medical assistant, while allowing doctors to review conversations, validate AI-generated responses, provide corrections, and coordinate appointments.

## 🚀 Key Features

- **AI-Powered Medical Chat:** Patients can ask medical-related questions through Telegram.
- **RAG-Based Responses:** Retrieves relevant information from a knowledge base to generate context-aware answers.
- **Conversation Memory:** Stores patient messages and AI responses using a shared session ID.
- **AI Conversation Summarization:** Generates concise summaries of patient conversations.
- **Doctor-in-the-Loop Review:** Sends conversation summaries to doctors for human review.
- **Doctor Confirmation:** Allows doctors to confirm AI-generated information.
- **Doctor Corrections:** Enables doctors to provide corrections that are delivered directly to patients.
- **Appointment Coordination:** Allows patients to share their availability and doctors to suggest appointment dates and times.
- **Workflow Automation:** Uses separate n8n workflows to manage patient conversations, summaries, and doctor actions.

## 🛠️ Technologies Used

- n8n – Workflow Automation
- Telegram Bot API – Patient and Doctor Communication
- Google Gemini – AI Processing and Summarization
- Retrieval-Augmented Generation (RAG) – Knowledge Retrieval
- Data Tables – Conversation Storage and Session Management

## 🔄 System Workflow

1. The patient starts a conversation with the Telegram bot.
2. The RAG system processes the question and generates an AI response.
3. Patient messages and AI responses are stored in the conversation memory.
4. When the patient ends the conversation, the system retrieves the conversation history.
5. AI generates a concise summary and sends it to the doctor.
6. The doctor reviews the summary and chooses to:
   - Confirm the AI response.
   - Provide a correction.
   - Coordinate an appointment.
7. The system delivers the doctor's decision or appointment details to the patient through Telegram.

## 🏗️ Project Architecture

The project is organized into separate automation workflows:

- **Patient Workflow:** Handles Telegram messages, RAG interactions, and conversation storage.
- **Doctor Summary Workflow:** Retrieves conversation history, generates summaries, and sends review options to the doctor.
- **Doctor Actions Workflow:** Handles doctor decisions, corrections, and appointment coordination.

## ⚠️ Disclaimer

This project is an AI-assisted medical information system and is not a replacement for professional medical diagnosis or treatment. Doctor review is an essential part of the workflow.

## 👨‍💻 Project Goal

To build a human-supervised AI medical assistant that improves access to medical information, organizes patient conversations, and supports communication between patients and doctors.
