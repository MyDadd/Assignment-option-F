# Assignment 1: AI System Specification
**Course:** Introduction to Artificial Intelligence  
**Framework:** PEAS Framework and Task Environment Analysis (Russell & Norvig, Chapter 2)  
**System Selected:** Voice-Based Virtual Assistant for Multilingual Customer Support  

---

## Task 1: PEAS Specification

* **Performance Measure:**
    * **First-Contact Resolution (FCR) Rate:** Percentage of customer issues successfully resolved during the initial call stream without requiring human escalation or a callback.
    * **Language Intent Classification Accuracy:** Precision and recall in identifying user intent and sentiment across multiple supported languages and dialects.
    * **Average Handling Time (AHT) & Latency:** The mean time taken to resolve an issue, including system-level text-to-speech (TTS) and large language model (LLM) generation latency (optimized to keep response delay under 1.5 seconds).
    * **Customer Satisfaction (CSAT) Score:** Post-call automated survey rating reflecting the user's perceived helpfulness, clarity, and naturalness of the interaction.

* **Environment:**
    * Public switched telephone networks (PSTN) and Voice over IP (VoIP) digital streaming channels.
    * Diverse customer demographics with high variance in acoustic environments (background noise, cross-talk, weak cellular signals).
    * Varying human speech characteristics including accents, colloquialisms, code-switching (mixing languages), and emotional states (frustration, urgency).
    * Backend corporate infrastructure including Customer Relationship Management (CRM) databases, order fulfillment systems, and strict data-privacy regulations (e.g., GDPR, PCI-DSS).

* **Actuators:**
    * **Text-to-Speech (TTS) Synthesizer:** Generates life-like, emotionally appropriate vocal audio streams back to the user's telephone/VoIP channel.
    * **Database Management API / CRM Connector:** Executes programmatic changes such as modifying customer records, processing order cancellations, issuing refunds, or updating account statuses.
    * **Routing Gateway / Telephony Switch:** Soft-transfers the call stream seamlessly to a human agent tier when escalation metrics are triggered.
    * **Session State Manager:** Sends digital telemetry, transcripts, and log payloads to internal analytical dashboards.

* **Sensors:**
    * **Audio Stream Ingestion Interface:** Captures real-time digital audio signals (PCM/WAV) from the user's microphone over telephony protocols.
    * **Automatic Speech Recognition (ASR) Engine:** Converts incoming audio signals into structured text tokens for natural language parsing.
    * **CRM Data Fetching Webhooks:** Retrieves historical customer profile data, transactional records, and interaction logs at call initialization.
    * **Dual-Tone Multi-Frequency (DTMF) Decoder:** Senses numerical keypad inputs pressed by the user during interactive voice response (IVR) fallback phases.

---

## Task 2: Environment Classification

* **Fully Observable vs. Partially Observable**
    * **Choice:** Partially Observable.
    * **Justification:** The agent cannot directly observe the internal mental state, true satisfaction, or exact intent of the customer, and must infer them purely through ambiguous, noise-contaminated audio inputs and text tokens.
* **Single-agent vs. Multi-agent**
    * **Choice:** Multi-agent.
    * **Justification:** The system operates in a competitive or cooperative environment alongside the human caller (whose behavioral choices impact the outcome) and potentially concurrent automated backend microservices or secondary live agents.
* **Deterministic vs. Stochastic**
    * **Choice:** Stochastic.
    * **Justification:** The transition to the next environmental state is uncertain, as identical agent utterances can result in completely different customer responses, emotional shifts, or unexpected network connection drops.
* **Episodic vs. Sequential**
    * **Choice:** Sequential.
    * **Justification:** Current conversational responses heavily influence all future states of the interaction, meaning poor handling at the start of a call directly compromises the ultimate resolution and CSAT score.
* **Static vs. Dynamic**
    * **Choice:** Dynamic.
    * **Justification:** The task environment changes continuously while the agent is processing text or executing LLM inference; for instance, the customer may interrupt, hang up, or speak over the agent.
* **Discrete vs. Continuous**
    * **Choice:** Continuous.
    * **Justification:** The underlying acoustic audio stream, voice pitches, timing intervals between speech, and operational latency metrics are real-valued, continuous physical and temporal dimensions.

---

## Task 3: Critical Analysis

### 1. Greatest Technical Challenge
The **Stochastic** nature of the environment presents the most formidable technical barrier for an AI engineer building this system. While dynamic or continuous streams can be handled through robust engineering pipelines (like streaming speech frames via WebSockets), predicting and guiding human conversation is fundamentally non-deterministic. A customer might shift topics unexpectedly, use sarcastic remarks that invert sentiment, or exhibit language code-switching within a single sentence. Designing an agent that maintains a coherent conversation state, avoids hallucinated policies, and reliably steers the dialogue toward issue resolution under highly unpredictable human behavior requires sophisticated, deeply aligned guardrails and stateful tracking logic.

### 2. Utility Function and Behavioral Trade-off
To effectively balance conversational speed (low latency to prevent awkward silences) against conversational safety and accuracy (preventing misinformation or inappropriate tone), we implement the following multi-attribute utility function:

$$U = 0.65 \cdot \text{Accuracy} + 0.35 \cdot \left(1 - \frac{\text{Latency}}{\text{Max\_Allowed\_Latency}}\right)$$

Where **Accuracy** is the semantic correctness and policy safety score ($[0,1]$), and **Latency** is the round-trip response time in seconds.

**Impact of Doubling the Weight of the Utility Component:**
If we modify the system to maximize precision at all costs—doubling the weight given to **Accuracy** relative to speed—the agent's operational profile will shift drastically. It will become highly risk-averse. Instead of streaming fast, probabilistic answers, the system will route requests through deeper multi-step validation loops, larger context windows, and secondary moderation layers before speaking. While this completely minimizes compliance risks and mistakes, the conversational cadence will degrade; the assistant will introduce noticeable, unnatural pauses (high latency) before responding, potentially frustrating users who expect instant, human-like verbal feedback.

---

## Task 4: Structured Representation

Below is the machine-readable JSON representation of the system configuration as required for automated grading systems.