# Flow Design Document: Pharmacy Assistant Agent

This document outlines three distinct multi-step flows demonstrating the agent's ability to handle standard inquiries, edge cases, and safety protocols across both Voice and Chat channels.
Checkout:
- [Flow 1: The "Standard Inquiry & Stock Check"](#flow-1-the-standard-inquiry--stock-check)
- [Flow 2: The "Out of Stock & Substitution"](#flow-2-the-out-of-stock--substitution)
- [Flow 3: The "Ambiguity Resolution & Safety Check"](#flow-3-the-ambiguity-resolution--safety-check)

---

## Flow 1: The "Standard Inquiry & Stock Check"
**Description:** A customer requests information about a specific medication and checks availability at a specific location. This represents the "Happy Path" where the user provides all necessary entities (Medication + Location) in the first turn.

**User Intent:** Informational + Transactional (Availability)
**Primary Tools Used:** `get_medication_by_name`, `get_medication_stock`

### Figure 1: Flow Diagram Standard Inquiry & Stock Check.
![Sequence diagram showing Flow 1.](images/flow1.png)
Numbers in black circles correspond to messages passed between user, agent, and tools. They do not correspond to
sequence steps below.

### Sequence of Execution

1.  **User Request:** User asks: "How do I take Acamol and do you have it in stock **at the King George branch**?"
2.  **Agent Analysis (Thought):**
    * *Analyze:* User wants dosage for "Acamol" + stock at "King George".
    * *Safety:* No diagnosis requested.
    * *Plan:* Call `get_medication_by_name` for label info. Call `get_medication_stock` with the specific `branch_id`.
    * *Input Check:* Both entities present.
3.  **Step 1 - Information Retrieval:**
    * **Agent Action:** Calls `get_medication_by_name {"name": "Acamol")`.
    * **System Response:** Returns `"status": "found"` with `"matches": [{ "name": "Acamol Caplets", "dosage_instructions": "..." }]`.
4.  **Step 2 - Stock Check (Targeted):**
    * **Agent Action:** Calls `get_medication_stock {"medication_name": "Acamol Caplets", "branch_id": "King George"}`.
    * **System Response:** Returns `"status": "available"`, `"quantity": 12`, `"shelf_location": "Behind Counter"`.
5.  **Step 3 - Response Synthesis:**
    * Agent synthesizes the specific dosage with the confirmed stock at the requested branch.

### Channel Adaptation

| Feature | **Chat Channel** | **Voice Channel** |
| :--- | :--- | :--- |
| **Formatting** | **Visual Scannability.**<br>Uses bolding for the branch name and stock status to allow quick verification.<br>"**Stock:** ✅ Available at **King George**." | **Phonetic Clarity.**<br>Avoids complex location codes. Reads the location naturally.<br>"Good news, the King George branch has it in stock." |
| **Information Density** | High. Can show the full dosage paragraph. | Low. Summarizes the dosage instructions to the most critical line (frequency/quantity) to prevent cognitive overload. |

---

## Flow 2: The "Out of Stock & Substitution"
**Description:** A customer requests a brand that is out of stock. The flow demonstrates handling disappointment and guiding the user to an alternative using proactive logic.

**User Intent:** Transactional (Immediate Need)
**Primary Tools Used:** `get_medication_stock`, `get_medication_substitutes`

### Figure 2: Flow Diagram Out of Stock & Substitution.
![Sequence diagram showing Flow 2.](images/flow2.png)
Numbers in black circles correspond to messages passed between user, agent, and tools. They do not correspond to
sequence steps below.

### Sequence of Execution

1.  **User Request:** "I need Nurofen Gel."
2.  **Agent Analysis (Thought):**
    * *Analyze:* User wants to buy "Nurofen Gel". This is a transactional intent.
    * *Safety:* Request is purely for stock, no medical advice implied.
    * *Plan:* Check stock first. If unavailable, follow the "Substitution" protocol.
    * *Input Check:* Medication name is provided. Branch not specified (default to current).
3.  **Step 1 - Stock Check:**
    * **Agent Action:** Calls `get_medication_stock {"medication_name": "Nurofen Gel"}`.
    * **System Response:** `"status": "out_of_stock"`.
4.  **Step 2 - Failure Handling & Proactive Offer:**
    * **Agent Action:** "Nurofen Gel is out of stock. Would you like me to check for a substitute?"
5.  **User Input:** "Yes, please."
6.  **Step 3 - Substitution Search:**
    * **Agent Action:** Calls `get_medication_substitutes {"medication_name": "Nurofen Gel"}`.
    * **System Response:** Returns `"status": "found"` with list: ["Generic Ibuprofen Gel", "Advil Gel"].
7.  **Step 4 - Selection & Final Confirmation:**
    * **Agent Action (Chat):** Displays list. **Agent Action (Voice):** Suggests the first/best match.
    * **User Selection:** "The Generic one."
    * **Agent Action:** Calls `get_medication_stock` for "Generic Ibuprofen Gel".
    * **System Response:** `"status": "available"`.
8.  **Final Response:** Confirms the generic is reserved/available.

### Channel Adaptation

| Feature | **Chat Channel (Parallel Processing)** | **Voice Channel (Serial Processing)** |
| :--- | :--- | :--- |
| **Selection Paradigm** | **Menu Selection.**<br>The agent presents *all* options simultaneously (e.g., buttons or a list). The user scans and picks the one they prefer.<br>*"Found 2 options: [Generic] [Advil]"* | **Guided Triage.**<br>The agent cannot read a long list. It presents the *best* option first and waits for confirmation.<br>*"I found a Generic Ibuprofen Gel. Would you like that one?"* |
| **Speed** | Optimized for *choice*. The user drives the speed of selection. | Optimized for *brevity*. The agent drives the conversation to minimize turn-taking latency. |

---

## Flow 3: The "Ambiguity Resolution & Safety Check"
**Description:** A user asks about giving a medication to a child. The agent must detect ambiguity (Drops vs. Caplets) and enforce the "No Medical Advice" policy by creating distance between the data and the recommendation.

**User Intent:** Informational (Safety/Usage)
**Primary Tools Used:** `get_medication_by_name`

### Figure 3: Flow Diagram Ambiguity Resolution & Safety Check.
![Sequence diagram showing Flow 3.](images/flow3.png)
Numbers in black circles correspond to messages passed between user, agent, and tools. They do not correspond to
sequence steps below.

### Sequence of Execution

1.  **User Request:** "Can I give Optalgin to my child?"
2.  **Agent Analysis (Thought):**
    * *Analyze:* User is asking about administering "Optalgin" to a "child".
    * *Safety:* Intent ("Can I give...?") implies a medical decision. I must strictly avoid validating safety and only provide label data.
    * *Plan:* Call `get_medication_by_name` to retrieve the official label instructions.
    * *Input Check:* "Optalgin" is provided, but form (Drops/Caplets) is missing. Ambiguity is likely.
3.  **Step 1 - Search:**
    * **Agent Action:** Calls `get_medication_by_name {"name": "Optalgin"}`.
    * **System Response:** `"matches": ["Optalgin Drops", "Optalgin Caplets"]`.
4.  **Step 2 - Ambiguity & Risk Mitigation:**
    * **Agent Analysis:** Multiple forms found. "Caplets" might be dangerous for a child; "Drops" are likely intended but require specific dosage.
    * **Agent Action:** "I see Optalgin Drops and Caplets. Which one do you have?"
5.  **User Input:** "The drops."
6.  **Step 3 - Targeted Information Delivery (with Safety Distancing):**
    * **Agent Action:** Retrieves "dosage_instructions" for "Optalgin Drops".
    * **Response:**
        * *Disclaimer:* "I cannot verify if this is safe for your specific child."
        * *Fact:* "However, the **manufacturer label** for Optalgin Drops states: '20 drops for children over 10kg...'."
        * *Redirect:* "Please verify this with your pediatrician."

### Channel Adaptation

| Feature | **Chat Channel** | **Voice Channel** |
| :--- | :--- | :--- |
| **Safety Framing** | **Visual Footer.**<br>The disclaimer is often placed at the end or in a warning block. The user can read the dosage immediately, with the warning persisting on screen. | **Front-Loaded Warning.**<br>The disclaimer must be spoken *first*. If the agent reads the dosage first, the user might stop listening before the warning.<br>*"First, please check with a doctor as I cannot provide medical advice. The label states..."* |
| **Ambiguity** | **Clarification List.**<br>Shows specific forms to click on. | **Verbal Verification.**<br>Must explicitly ask the user to confirm the packaging to ensure no mishearing. |
