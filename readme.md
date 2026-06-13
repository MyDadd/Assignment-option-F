# Assignment 1: AI System Specification

**Course:** Introduction to Artificial Intelligence  
**Option:** G — Fraud Detection System for Digital Payments and Banking Transactions  

---

## Task 1: PEAS Specification

### System Overview

The agent is an automated **Fraud Detection System** deployed within a digital payment infrastructure. It operates in real time, evaluating every incoming transaction and deciding whether to approve, flag for review, or block it — all within milliseconds.

---

### Performance Measures

1. **Fraud Recall (True Positive Rate):** The fraction of genuinely fraudulent transactions that the system successfully identifies. Missing fraud directly translates to financial loss.
2. **False Positive Rate:** The fraction of legitimate transactions incorrectly declined. High false positives damage customer trust and increase support costs.
3. **Mean Detection Latency (ms):** The average time between a transaction being initiated and a decision being made. Real-time payment rails impose strict sub-second SLAs.
4. **F1-Score (Weighted):** The harmonic mean of precision and recall, weighted to reflect the cost asymmetry between missed fraud and false alarms.
5. **Monthly Financial Loss Prevented (USD):** The total dollar value of fraudulent transactions blocked, used as a business-level performance indicator.

---

### Environment

The agent operates within **live digital payment networks** — covering card-present (POS terminals), card-not-present (e-commerce), mobile wallet transfers, and wire transactions. It spans multiple currencies, time zones, merchant categories, and device types simultaneously. The environment includes millions of transactions per hour arriving as a continuous data stream, and is characterized by an adversarial landscape where fraudsters actively study and probe the detection system to evade it.

---

### Actuators

- **Transaction Approval/Denial Engine:** Issues a real-time pass or block decision to the payment gateway before the transaction settles.
- **Risk Score Broadcaster:** Sends a numerical risk score to downstream systems such as card issuers and merchant platforms for their own downstream logic.
- **Fraud Analyst Alert Dispatcher:** Routes high-uncertainty cases to a human review queue rather than making an autonomous block decision.
- **Account Temporary Freeze Module:** Suspends account access when a pattern strongly suggests account takeover or credential compromise.
- **Customer Notification System:** Sends real-time SMS or email alerts to the cardholder for flagged transactions, enabling self-verification.

---

### Sensors

- **Real-Time Transaction Stream:** Captures transaction amount, merchant ID, merchant category code, timestamp, currency, and payment channel for every event.
- **Cardholder Behavioral Profile:** Historical spending patterns, typical merchant categories, average transaction frequency, and known home/office geolocation anchors.
- **Device Fingerprint Data:** Device ID, operating system version, app or browser signature, IP address, and derived geolocation coordinates.
- **Network Metadata Signals:** IP reputation scores, VPN and proxy detection flags, and elapsed time since last successful login.
- **Velocity Signals:** Count of transactions in the last 1, 5, and 60 minutes originating from the same card, device, or IP address.
- **Authentication Event Signals:** OTP delivery and verification outcomes, biometric check results, and 3D Secure challenge responses.

---

## Task 2: Environment Classification

| Dimension | Classification | Justification |
|---|---|---|
| Observability | **Partially Observable** | The agent observes transaction metadata and behavioral signals, but the cardholder's true intent, device compromise status, and attacker strategy are entirely hidden from it. |
| Agents | **Multi-agent** | Fraudsters act as adversarial agents who continuously adapt to evade detection, while card issuers, merchant risk engines, and customer verification services all operate as independent agents within the same environment. |
| Determinism | **Stochastic** | Identical transaction features can belong to either a legitimate purchase or a stolen card being used; observable inputs alone cannot determine the outcome with certainty. |
| Temporal | **Sequential** | Each transaction must be assessed in the context of prior ones on the same account. A $1 probe charge followed immediately by a $4,000 purchase is far more suspicious than either event in isolation. |
| Pace | **Dynamic** | Fraud patterns and attack vectors evolve continuously and independently of the agent's decisions. New attack types like synthetic identity fraud or account takeover emerge in production without warning. |
| State Space | **Continuous** | Risk scores, transaction amounts, velocity counts, and behavioral distance metrics are all real-valued. There are no natural discrete thresholds that cleanly separate fraud from legitimate activity. |

---

## Task 3: Critical Analysis

### 3.1 — Greatest Technical Challenge

The most punishing dimension for an AI engineer building this system is the **adversarial multi-agent nature** of the environment. Most machine learning deployment problems deal with passive distribution shift — the world changes on its own, and the model needs to keep up. Fraud detection is fundamentally different: the attacker actively studies the detection system and modifies behavior in direct response to it.

When the model learns to flag transactions above a certain amount from new devices, attackers begin making smaller test charges first. When geographic anomalies are penalized, attackers route transactions through local IP proxies. This creates a feedback loop that no static trained model can fully handle. The technical implication is significant: the system requires continuous retraining pipelines, concept drift detectors, adversarial training strategies, and production monitoring — all of which are considerably harder to build and maintain than a standard supervised classifier. No other dimension in the list forces this level of architectural complexity at inference time.

### 3.2 — Utility Function and Trade-off Analysis

The core engineering trade-off in fraud detection is between **security and customer experience**. A system tuned to maximize fraud recall will inevitably block many legitimate transactions, frustrating genuine customers and driving churn. A system tuned for precision lets some fraud through to avoid inconveniencing users.

A principled utility function that captures this trade-off is:

```
U = α · FraudPrevented($) − β · FalseAlarmCost − γ · DetectionLatency(ms)
```

With baseline weights: **α = 0.5, β = 0.35, γ = 0.15**

- `FraudPrevented($)` represents the financial value of blocked fraudulent transactions.
- `FalseAlarmCost` captures the combined cost of declined legitimate transactions — including customer service calls, lost revenue, and churn risk.
- `DetectionLatency(ms)` penalizes decisions that violate the real-time processing SLA.

**Effect of doubling α to 1.0:**  
The agent would lower its internal decision threshold significantly, flagging more borderline transactions as fraudulent. Fraud recall would improve, but the false positive rate would rise sharply. In practice, this means more legitimate customers getting blocked at checkout — increasing call center load, damaging customer satisfaction scores, and potentially attracting regulatory scrutiny for disproportionate account restrictions. This mirrors the behavior seen in over-tuned fraud models at financial institutions that prioritize loss prevention over cardholder experience, often to their long-term detriment.

---

## Task 4: Structured Representation

See [`spec.json`](./spec.json) for the machine-readable PEAS and environment classification output.