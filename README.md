# 🤖 Autonomous AI Influencer Pipeline

**Stack:** n8n, ComfyUI, Ollama (Local LLM), Google Gemini, Instagram Graph API.

---

## Overview

This project is a fully autonomous end-to-end pipeline that manages the social media presence of an AI Persona.  
Unlike simple scheduling tools, this system acts as a creative agency: it researches trends, analyzes its own past performance, generates visual concepts, renders them locally using FLUX models, performs quality control on itself, and publishes content.

The system is designed to run locally to leverage high-end GPU compute for image generation while utilizing cloud orchestration for workflow management.

*(See `/assets` for full canvas screenshots)*

---

## 🚀 Key Features

### 1. Humanization & "Jitter"
To avoid bot detection and mechanical posting patterns, the workflow initiates with a **Random Jitter** logic, delaying execution by **1–5 minutes** randomly after the scheduled trigger.

### 2. Context-Aware Content Strategy
The system does not post in a vacuum.

- **Self-Reflection:** Fetches the last 5 posts from Instagram to analyze the visual grid and caption tone.  
- **Trend Research:** An AI Agent (Gemini-webSearch) researches trends relevant to the persona’s niche (Minimalist/Cozy/Slow-living).  
- **Concept Generation:** Synthesizes past performance with new trends to propose a unique post concept.

### 3. Local Generative Pipeline (ComfyUI)
Images are generated locally, not via paid APIs.

- **Model:** Flux with custom LoRA for character consistency.  
- **Prompt Engineering:** Dynamic prompt construction based on the approved concept.  
- **Control:** ComfyUI is orchestrated through n8n.

### 4. Automated Quality Control (The "Critic")
A separate Vision LLM (Ollama/QwenVL-32B) acts as a strict art director and inspects each generated image for:

- Anatomical correctness (hands, eyes)  
- Safety & NSFW filtering  
- Aesthetic consistency with the "Natia" brand  

**Self-Healing:**  
If the image fails inspection (Score < 0.85), the system triggers a re-generation loop with varied parameters.

### 5. Deployment & Logging

- **Instagram:** Direct upload via Graph API  
- **Google Sheets:** Logs successful posts, failed attempts, and QC scores  
- **Telegram:** Real-time push notifications for success or critical failure  

---

## 🛠️ Tech Stack & Architecture

- **Orchestrator:** n8n (Self-hosted)  
- **Visual Generation:** ComfyUI (Flux)  
- **Vision & QC:** Ollama (Qwen-VL locally)  
- **Creative Logic:** Google Gemini  
- **Documentation:** Google Sheets  
- **Infrastructure:** Local GPU Server exposed via Tunnel  

---

## 📂 Project Structure

/assets - Diagram of the workflow and output examples
