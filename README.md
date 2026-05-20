# AI-First CRM HCP Module

An AI-driven Customer Relationship Management (CRM) module designed for Life Science field representatives to interact with Healthcare Professionals (HCPs). This project features a split-screen interface with an automated read-only CRM form on the left and a conversational AI assistant on the right.

## Features

- **Split-Screen Interface:** Real-time synchronization between the AI chat and the CRM form.
- **AI-Driven Data Entry:** The form fields are populated automatically based on natural language interactions.
- **LangGraph Agent Framework:** Powers the intelligent parsing and tool selection of the AI assistant.
- **Groq LLM Integration:** Uses the `gemma2-9b-it` model for ultra-fast, intelligent NLP.
- **Modern UI:** Built with React, Redux, and custom CSS for a glassmorphic, dark-mode aesthetic.
- **Backend APIs:** Built with Python and FastAPI.

## Technologies Used

- **Frontend:** React.js, Vite, Redux Toolkit, Vanilla CSS
- **Backend:** Python, FastAPI, SQLAlchemy, SQLite (Easily configurable to PostgreSQL by changing the database URL in `database.py`)
- **AI/LLM:** LangGraph, LangChain, Groq API (gemma2-9b-it)

## LangGraph AI Agent & Tools

### Role of the LangGraph Agent
The LangGraph agent acts as the orchestrator of the conversational interface. It receives the natural language input from the user (field representative) along with the current state of the form. Based on the user's intent, the agent autonomously decides whether it needs to extract data to log a new interaction, edit an existing field, or trigger other sales-related activities. It maintains the conversation state and routes requests to the appropriate specialized tools, returning structured JSON actions that the frontend Redux store uses to update the UI in real-time.

### The 5 Agent Tools

1. **Log Interaction (Mandatory):** Extracts key entities (HCP Name, Interaction Date, Discussed Product, Sentiment, Shared Materials) from a natural language description and populates the CRM form fields.
2. **Edit Interaction (Mandatory):** Updates specific fields in an already filled CRM form based on user corrections (e.g., "Change the sentiment to positive") without overwriting existing correct data.
3. **Schedule Follow-up:** Extracts dates and topics to schedule follow-up meetings or reminders with the HCP.
4. **Send Marketing Material:** Triggers an action to email specific brochures or clinical trial data to the HCP.
5. **Escalate Query:** Flags complex medical questions from the HCP to be escalated to a Medical Science Liaison (MSL) with a specific priority level.

## How to Run the Project

### Prerequisites
- Node.js (v16+)
- Python (v3.9+)
- A Groq API Key

### Backend Setup
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the FastAPI server:
   ```bash
   uvicorn main:app --reload
   ```
   The backend will start on `http://localhost:8000`.

### Frontend Setup
1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open the provided local URL (usually `http://localhost:5173`) in your browser.
5. Upon first load, you will be prompted to enter your Groq API Key. This is saved securely in your browser's local storage.

## Author
Developed as part of the Assignment Round.
