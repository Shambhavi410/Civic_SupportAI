# Civic Support AI: Multilingual Agentic RAG for Government Schemes


> **Project Description:** An Agentic RAG system built with LangGraph, Qdrant, and Whisper. It provides accurate, voice-based government scheme recommendations in English, Hindi, and Hinglish without reliance on commercial APIs.

## Overview
Civic Support AI is a voice-first ecosystem designed to simplify and democratize access to government welfare programs in India. 

Navigating official government portals and complex documentation can present a barrier to entry for many citizens. This project bridges that gap by functioning as a digital civic agent. Users can interact with the system via voice or text in their native language or Hinglish. The system processes these inputs and provides immediate, eligibility-verified scheme recommendations through a conversational interface.

## Key Features
* **Voice-First Interface:** Accepts audio inputs via OpenAI Whisper and generates speech responses utilizing gTTS.
* **Native Multilingual Processing:** Processes English, Hindi, and Hinglish inputs using background translation (`deep-translator`), ensuring inclusivity without specialized language models.
* **State Machine Architecture:** Powered by LangGraph, the agent utilizes a deterministic routing system to actively probe for missing mandatory parameters (e.g., annual income) before executing database queries.
* **Deterministic Retrieval:** Employs the Qdrant Vector Database with strict metadata filtering. Semantic searches are bounded by hard constraints like user income limits, ensuring output accuracy and preventing AI hallucinations.
* **Cost Efficiency:** Designed to operate locally. It utilizes open-source HuggingFace embeddings (`all-MiniLM-L6-v2`), local speech-to-text (`Whisper`), and local translation libraries, bypassing commercial LLM API costs.
* **Contextual Session Memory:** Maintains user state (income, profession, intent) throughout the session to facilitate natural, multi-turn conversations.

## System Architecture

1. **Ingestion:** Official government scheme documentation is parsed and embedded into the Qdrant Vector Database alongside relevant metadata (e.g., maximum income limits, target demographics).
2. **Input Processing:** User audio is transcribed via Whisper. Regional language or Hinglish input is translated to English for backend processing.
3. **Entity Extraction:** The system extracts financial figures and professional intents using local semantic embeddings and regex pattern matching.
4. **State Routing:** LangGraph evaluates the current state matrix. If mandatory context is missing, it routes to an information-gathering node.
5. **Hybrid Search:** Queries Qdrant utilizing semantic similarity, constrained by definitive metadata filters derived from the user's state.
6. **Output Generation:** The retrieved context is formatted, translated back to the user's selected language, and synthesized into speech.

Here is a detailed breakdown of the **Civic Support AI** workflow. This section is ideal for your GitHub `README.md` or a technical presentation.

---

## Technical Workflow

The system operates through a sequential, six-stage pipeline designed to ensure data integrity and user inclusivity.

### 1. Data Ingestion & Indexing

* **Source Processing**: Official government policy documents (PDFs) are converted into a structured JSON format.
* **Vector Embedding**: Textual data is passed through the `all-MiniLM-L6-v2` HuggingFace transformer to create 384-dimensional dense vectors.
* **Payload Storage**: These vectors are stored in a **Qdrant** collection alongside strict metadata, specifically `max_income_limit` and `category`.

### 2. Multimodal Input Handling

* **Acoustic Transcription**: User audio is captured via the Gradio interface and processed locally using the **OpenAI Whisper** "base" model.
* **Multilingual Translation**: If the input is in Hindi or Hinglish, the `deep-translator` library automatically maps it to English to ensure the logic engine can process it accurately.

### 3. Entity Extraction & Intent Resolution

* **Parameter Identification**: The system uses regex patterns to extract financial thresholds (e.g., "5 lakhs") and local keyword matching to identify professional categories (e.g., "farmer", "student").
* **Semantic Understanding**: Beyond keywords, the system compares query embeddings against "intent anchors" to determine if the user is seeking a loan, pension, or training.

### 4. Agentic State Machine (LangGraph)

* **Conditional Routing**: The system checks the current state for mandatory information.
* **Probing Node**: If the `income` parameter is missing ($= 0$), the graph routes the user to an information-gathering node instead of searching the database.
* **Contextual Persistence**: Browser session state (`gr.State`) ensures that once an income is provided, it is remembered for all subsequent queries in that session.

### 5. Deterministic Retrieval

* **Filtered Vector Search**: The system executes a search in Qdrant using the English query vector.
* **Hard Constraints**: The search is mathematically bounded by a `Must` filter, ensuring the `max_income_limit` in the database is greater than or equal to the user's declared income. This prevents the AI from recommending schemes for which the user is ineligible.

### 6. Response Synthesis & Voice Output

* **Translation**: The English response from the database is translated back into the user's selected language (Hindi or English).
* **Speech Synthesis**: The final text is passed to **gTTS** to generate an MP3 file.
* **Autoplay**: The audio is returned to the Gradio UI with an `autoplay` trigger for a seamless "talk-back" experience.

---

## Installation & Setup

### Prerequisites
Ensure you have Python 3.8 or higher installed. You may also require `ffmpeg` installed on your system for Whisper to process audio correctly.

### 1. Clone the repository
```bash
git clone [https://github.com/your-username/civic-support-ai.git](https://github.com/your-username/civic-support-ai.git)
cd civic-support-ai

```

### 2. Install dependencies

```bash
pip install -qU qdrant-client sentence-transformers langchain-community langgraph gradio openai-whisper gTTS deep-translator

```

### 3. Prepare the Knowledge Base

Ensure your `data.json` file containing the structured government schemes is located in the root directory. The required JSON schema is as follows:

```json
[
  {
    "text": "Full scheme description text...",
    "metadata": {
      "scheme_name": "Official Scheme Name",
      "max_income_limit": 500000,
      "category": "farmer"
    }
  }
]

```

### 4. Run the Application

```bash
python app.py

```

*The Gradio interface will initialize and can be accessed locally at `http://127.0.0.1:7860`.*

## Usage Workflow

Once the application is running, the standard interaction flow is as follows:

1. **Initialization:** The user states their profession (e.g., "I am a student").
2. **Parameter Gathering:** The state machine detects missing income data and prompts the user for their approximate annual income.
3. **Processing & Retrieval:** The user provides their income (in English, Hindi, or Hinglish). The system translates the input, updates the session state, and queries Qdrant for schemes matching both the semantic intent and the hard income threshold.
4. **Multilingual Output:** The system returns the highly relevant schemes, translating the text and generating audio in the user's specified language.

## Future Roadmap

* [ ] **Automated Document Parsing:** Integrate a pipeline to automate the conversion of raw government PDFs into the required JSON schema.
* [ ] **Expanded Language Support:** Extend translation and TTS nodes to officially support additional regional languages (e.g., Marathi, Bengali, Tamil, Telugu).
* [ ] **Application Integration:** Implement direct routing to official government application portals based on the retrieved schemes.


```

```
