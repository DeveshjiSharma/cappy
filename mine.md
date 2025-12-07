# Part 4: Implementation Details (Devesh)

This document details the actual code implementation of the Travel Planner system. It covers how we built the Backend, the Agentic logic, Tool integrations, and the Frontend.

---

## 4.1 Backend Implementation (FastAPI)
**Key File:** `backend/main.py`

*   **Framework Choice:** We chose **FastAPI** because it is purpose-built for high-performance AI microservices. Unlike Flask, it supports **Asynchronous (Async/Await)** operations natively. This is critical for our chatbot because LLM generation takes time (1-3 seconds); async allows the server to handle other requests while waiting for the LLM, preventing the server from freezing.
*   **API Structure:**
    *   **`/chat` endpoint:** The main entry point. It receives a JSON payload (User Message, Session ID), validates it using **Pydantic** models (ensuring data types are correct), and routes it to the agent.
    *   **Request/Response Model:** We use rigid Pydantic schemas (`ChatRequest`, `ChatResponse`) to ensure the frontend and backend always speak the same language. If the frontend sends budget as a string instead of a number, FastAPI rejects it instantly, preventing bugs deep in the logic.
    *   **Decoupling:** The backend is completely stateless regarding the *logic*. It relies on `memory.py` (SQLite) for state, meaning we can restart the server without losing user data.

**Talking Point:** "I implemented the backend using FastAPI to act as the bridge between our AI logic and the user. It uses Pydantic for rigid data validation and async handlers to ensure the server stays responsive even during long AI computations."

---

## 4.2 Agent Implementation (LangChain)
**Key File:** `backend/langchain_agent.py`

*   **The Brain:** We used **LangChain** to construct the agent. Specifically, we used the `create_tool_calling_agent` constructor. This is a modern approach where the LLM is explicitly aware of available tools and their signatures.
*   **System Prompt:** The behavior is defined in a strict System Prompt.
    *   *Identity:* "You are a professional travel expert."
    *   *Constraints:* We hardcoded rules like "If live weather data is provided, YOU MUST USE IT." This prevents the LLM from hallucinating weather based on its training data (which is cut off in the past).
*   **Execution Loop:** We use `AgentExecutor`. This manages the "Loop":
    1.  Agent receives user input.
    2.  Agent "thinks" and decides to call a tool (e.g., `weather_tool`).
    3.  Code executes the tool.
    4.  Agent receives tool output.
    5.  Agent generates the final natural language answer.
*   **Groq Integration:** We use `ChatGroq` as the LLM interface. This connects our LangChain setup to the Groq LPU inference engine for ultra-low latency.

**Talking Point:** "For the agent, I implemented a LangChain 'Tool-Calling Agent'. It operates in a loop: it observes the user input, decides which Python function to call (like weather or database search), executes it, and then synthesizes the answer. We use a strict system prompt to enforce behavioral guardrails."

---

## 4.3 Tool Integration
We built custom Python tools that the Agent can "wield" to interact with the real world.

*   **Weather Tool (`backend/tools/weather_tool.py`):**
    *   Wraps the **OpenWeatherMap API**.
    *   It accepts a `city` argument.
    *   It returns a structured string with Temperature, Humidity, and Conditions. We format this specifically so the LLM can easily read it.
*   **Routing Tool (`backend/tools/free_routes_tool.py`):**
    *   Integrates with free routing services (like OSRM).
    *   It calculates strict driving distances and durations between cities.
    *   We built this to ground the itinerary in reality—so the agent doesn't suggest driving 500km in 1 hour.
*   **RAG Tool (`backend/rag_pipeline.py`):**
    *   This is our "Knowledge Base" tool.
    *   It uses **FAISS** (Facebook AI Similarity Search) to find relevant paragraphs from our travel guide text files.
    *   The Agent calls this when users ask vague questions like "What are hidden gems in Paris?" where live data isn't needed, but specific factual knowledge is.

**Talking Point:** "I integrated three key tools. The Weather tool gives real-time awareness, the Routing tool ensures logistical feasibility, and the RAG tool provides deep domain knowledge from our curated documents. These turns the LLM from a text generator into a functional assistant."

---

## 4.4 Frontend Implementation (Streamlit)
**Key File:** `frontend/app.py`

*   **Why Streamlit?** We chose **Streamlit** to build the UI in pure Python. It allows us to rapidly prototype a chat interface without managing complex JavaScript state.
*   **Session State:** We use `st.session_state` to manage the chat history in the browser tab. This mirrors the backend memory but provides immediate UI feedback.
*   **Chat Components:** We use `st.chat_message` to render the conversation bubbles, distinguishing between 'user' and 'assistant' roles visually.
*   **API Client (`frontend/api_client.py`):**
    *   The frontend is "dumb"—it contains no business logic.
    *   It uses a dedicated `api_client` module to send HTTP POST requests to our FastAPI backend.
    *   This separation means we could replace the Streamlit frontend with a React Mobile App later without changing a single line of backend code.

**Talking Point:** "The frontend is built with Streamlit for rapid interactive development. It maintains a clean separation of concerns: the UI handles display and state, while all logic is offloaded to the backend via a dedicated API client I wrote. This ensures our architecture is scalable and modular."
