## 🧠 System Architecture & Logic Flow

### Workflow Lifecycle
The pipeline operates on a **locked-process** basis. Using a custom Lock mechanism, it ensures that a new execution cycle cannot begin if a previous generation loop is still processing (crucial for local GPU resource management).

---

### Phase 1: Contextual Data Aggregation
The workflow aggregates data from three sources:

1. **Internal Config:** Persona definition (Age, Style, Skin Tone, Hair).  
2. **External History:** HTTP Request to Instagram Graph API to retrieve recent media.  
3. **Visual Analysis:** Ollama (Qwen-VL) analyzes the retrieved images to determine the current *“Grid Vibe”*  
   (e.g., *"Is the grid too dark? Too many close-ups?"*).

---

### Phase 2: The Agentic Loop
A LangChain-based agent (Google Gemini) receives the context.

- **Input:** "Grid Vibe" + Persona Constraints  
- **Task:** Generate a JSON object containing a visual description, caption, and rationale  
- **Constraint:** The agent must ensure the new concept does **not** repeat the "Most Repeated Elements" from the last 5 posts.

---

### Phase 3: The Generative Loop (ComfyUI)
- The n8n workflow triggers a local shell command to ensure the ComfyUI server is running.  
- It then passes the generated prompt to a specific workflow API endpoint.

**Key Mechanics:**

- **Seed Control:** Random seeds generated within n8n to ensure variety.  
- **LoRA Injection:** Character LoRA injected at **1.0 strength** to maintain identity.

---

### Phase 4: The Inspection Gate (Quality Control)
A Vision Model evaluates the output image against a strict rubric.

#### QC Rubric (JSON Structure)

    {
      "quality_score": "number (0-1)",
      "likeness_score": "number (0-1)",
      "safe": "boolean",
      "approved": "boolean",
      "reason": "string"
    }

#### Logic
- **IF** `approved == true` **AND** `quality_score > 0.85` → Proceed to Upload  
- **IF** `approved == false` →  
  - Increment Retry Counter  
  - Adjust Seed  
  - Re-run Phase 3  
- **IF** Max Retries reached →  
  - Log Error  
  - Alert Admin via Telegram  

---

### Phase 5: Finalization
- **Metadata:** Hashtags appended based on the image content  
- **Upload:** Binary data pushed to Facebook Graph API  
- **Audit:** All prompt IDs, seeds, and decision logic appended to a Google Sheet for long-term fine-tuning