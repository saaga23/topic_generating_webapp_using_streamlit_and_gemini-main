# StemGen: Generative AI Adaptive Quiz Engine

[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

### 1. The "So What?" (Project Mandate)
Traditional educational platforms rely on static question banks that are expensive to curate and quick to exhaust. This project implements a **Generative Assessment Engine** that uses Google's **Gemini Pro** LLM to generate infinite, topic-specific STEM questions on demand.

**Core Objective:** Democratize access to personalized testing by replacing manual content creation with algorithmic generation, ensuring a unique learning path for every session.

### 2. Methodological Rigor
The system does not simply "prompt and print." It utilizes a **Structured Generation Pipeline**:

* **JSON Enforcement:** The prompt engineering strictly constrains the LLM to output a specific JSON schema (`question`, `choices`, `correct_answer`, `explanation`). This prevents hallucinated formats and ensures the Python frontend can programmatically validate user answers.
* **Stateful Interaction:** Leverages Streamlit's `session_state` to maintain context across re-runs, allowing for a seamless "Flashcard" user experience without page reloads resetting the score or history.
* **Error Handling:** Implements robust parsing logic to strip markdown artifacts (```json) from the LLM response before serialization, preventing runtime crashes common in raw LLM integration.

### 3. Key Capabilities
* **Infinite Scale:** Generates 100-level questions on *any* user-inputted topic (e.g., "Thermodynamics", "Linear Algebra", "Organic Chemistry").
* **Instant Feedback Loop:** Provides immediate validation and, crucially, an **AI-generated explanation** for *why* an answer is correct/incorrect, closing the pedagogical loop.
* **Dynamic UI:** Form-based radio buttons that lock upon submission to prevent answer-scumming.

### 4. Tech Stack
* **LLM Backend:** Google Generative AI (`gemini-pro`).
* **Frontend:** Streamlit (Reactive web framework).
* **Data Interchange:** JSON.

### 5. Repository Structure