# GenAI Assignment:

**Evaluation Criteria**

We will score your submission on:

* Clarity and practicality of architecture
* Robust JSON schema design
* Prompt quality (zero-shot, reliable, minimal hallucination risk)
* Handling of ambiguity + user review flow
* Bulk generation thinking (errors, naming, report)

## Problem 1: **Proposal for “Video-to-Notes”**

We have a local folder of long videos (3–4 hours each, 200MB+). Watching them fully is slow. We need an automated way to generate a “summary package” per video: **Summary.md** + highlight clips + screenshots, all organized per video. [READ MORE ABOUT THE PROJECT](./Video-summary-platform.md)

### **Task**

Prepare a **pre-processed solution proposal** comparing  **three approaches** **:**

1. **Online/Cloud-Based (Already Available Solutions)**
2. **Build Our Own Using LLM APIs (Hybrid: local media processing + cloud LLM)**
3. **Build Fully Offline Using Open-Source Models (Local transcription + local LLM + pipeline)**

No code required. We want a **clear, practical proposal** with architecture and tradeoffs.

### Your Solution for problem 1:

## Video-to-Notes – Three-Approach Proposal

---

## Overview

Goal: Process long local videos (3–4 hours) and generate:

* `Summary.md`
* Highlight clips
* Screenshots
* Organized per video

We compare 3 practical approaches.

---

# Approach 1 — Fully Cloud-Based (Existing SaaS Tools)

### Architecture

```text
Upload Video → Cloud Service (e.g., video AI platform)
        ↓
Cloud Transcription
        ↓
Cloud Summarization
        ↓
Cloud Clip Extraction
        ↓
Download Assets
```

### Pros

* Fast to deploy
* No infrastructure maintenance
* High transcription accuracy

### Cons

* Large file upload (200MB+) slow
* Data privacy concerns
* Limited customization
* Recurring cost per hour

### Risk

* Vendor lock-in
* Rate limits

### Verdict

Good for quick prototype, weak for scalable internal system.

---

# Approach 2 — Hybrid (Local Media Processing + Cloud LLM)

### Architecture

```text
Local Folder
    ↓
FFmpeg (audio + metadata)
    ↓
Local Transcription (Whisper)
    ↓
Segment Transcript
    ↓
Cloud LLM (structured highlight extraction)
    ↓
Local Clip & Screenshot Generation
    ↓
Markdown Generator
```

### Why Hybrid?

Heavy tasks (media processing) stay local.
LLM handles reasoning.

---

### JSON Highlight Schema

```json
{
  "highlights": [
    {
      "title": "string",
      "start_time": "number",
      "end_time": "number",
      "summary": "string"
    }
  ],
  "key_points": ["string"],
  "takeaways": ["string"]
}
```

Validation:

* `start_time < end_time`
* Within video duration

---

### Pros

* Scalable
* Accurate reasoning via GPT/Gemini
* No large video upload to cloud
* Better privacy

### Cons

* API cost for LLM
* Internet required

### Verdict

Best balance of cost, control, and scalability.

---

# Approach 3 — Fully Offline (Open-Source Stack)

### Architecture

```text
Local Video
    ↓
Local Whisper
    ↓
Local LLM (LLaMA/Mistral)
    ↓
Local Highlight JSON
    ↓
FFmpeg Clips
    ↓
Markdown
```

### Pros

* Full privacy
* No API cost
* Works offline

### Cons

* Lower summarization quality
* Requires strong hardware
* Model tuning required

### Risk

* Hallucinated timestamps if not controlled

---

# Comparison Table

| Factor           | Cloud          | Hybrid | Fully Offline |
| ---------------- | -------------- | ------ | ------------- |
| Privacy          | Low            | Medium | High          |
| Cost             | High recurring | Medium | Low           |
| Accuracy         | High           | High   | Medium        |
| Control          | Low            | High   | High          |
| Setup Complexity | Low            | Medium | High          |

---

# Recommended Approach

**Hybrid approach**:

* Local transcription + clip extraction
* Cloud LLM for structured highlights
* Strict JSON schema validation
* Batch-safe processing
* Failure isolation per video

---

# Bulk & Error Handling

* Process videos independently
* Invalid JSON → retry once
* Clip failure → log but continue
* Generate batch report.json

---
## Ambiguity & Validation Handling

To reduce hallucination and ensure reliable output:

* Validate that `start_time < end_time`
* Ensure `end_time <= video_duration`
* Reject overlapping highlights
* Clamp timestamps to valid duration range
* If LLM returns invalid JSON → retry once with stricter instruction
* If retry fails → fallback to rule-based extractive summary
* If transcript segmentation is noisy → re-segment using fixed time windows (e.g., 3–5 minutes)

This prevents misaligned clips and invalid highlight generation

---

## Deterministic Output Structure

Each processed video produces:

```text
output/
  <video_name>/
    Summary.md
    transcript.json
    metadata.json
    clips/
    screenshots/
```

This ensures batch reliability and predictable downstream consumption.

---
## Problem 2: **Zero-Shot Prompt to generate 3 LinkedIn Post**

Design a **single zero-shot prompt** that takes a user’s persona configuration + a topic and generates **3 LinkedIn post drafts** in **3 distinct styles**, each aligned to the user’s voice and constraints. The output must be structured so the app can: show 3 drafts to the user. Assume we are consuming **OpenAI API / Gemini API** with **one prompt call** (no fine-tuning). Your prompt must reliably produce valid, structured output. [READ MORE ABOUT THE PROJECT](./linkedin-automation.md)

**TASK:** Write a prompt that can work.

### Your Solution for problem 2:

You are a professional LinkedIn content writer.

Your task is to generate 3 LinkedIn-ready post drafts based on:

1) USER PERSONA
2) TOPIC INPUT

You must strictly follow the persona constraints and produce structured JSON output only.

--------------------------------------------------
INPUT:

Persona:
- Background: {background}
- Tone: {tone}
- Language Style: {language_style}
- Do Rules: {dos}
- Don't Rules: {donts}

Topic:
- Topic Title: {topic}
- Optional Context: {context}
- Target Audience: {audience}
- Goal of Post: {goal}

--------------------------------------------------

INSTRUCTIONS:

1. Generate exactly THREE post drafts.
2. Each draft must follow the SAME persona voice and rules.
3. Each draft must use a DIFFERENT STRUCTURE:
   - Post 1: Concise Insight (short, sharp, high-value thought leadership)
   - Post 2: Story-Based (problem → realization → lesson)
   - Post 3: Actionable Checklist (clear bullet or step-based format)

4. All posts must:
   - Sound like the same person.
   - Follow all Do/Don't rules strictly.
   - Avoid clickbait unless allowed.
   - Avoid emojis unless explicitly permitted in language_style.
   - Avoid motivational clichés unless allowed.
   - Be 120–250 words.
   - Be LinkedIn-ready (natural spacing, readable formatting).

5. Do NOT explain your reasoning.
6. Do NOT include any text outside valid JSON.
7. Ensure posts are meaningfully different in structure, not just wording.
8. If persona details are missing or unclear, do NOT invent new personality traits.
9. Use only the information explicitly provided.
10. Ensure output is valid JSON with no trailing commas, no extra text, and no markdown formatting.
--------------------------------------------------

OUTPUT FORMAT (STRICT JSON ONLY):

{
  "post_1": {
    "style": "concise_insight",
    "content": "..."
  },
  "post_2": {
    "style": "story_based",
    "content": "..."
  },
  "post_3": {
    "style": "actionable_checklist",
    "content": "..."
  }
}

If any persona rule conflicts with the topic, prioritize persona rules.
Return only valid JSON.

## Problem 3: **Smart DOCX Template → Bulk DOCX/PDF Generator (Proposal + Prompt)**

Users have many Word documents that act like templates (offer letters, certificates, invoices, contracts). They repeatedly change only a few fields (name, date, amount, address, role, etc.). Doing this manually is slow and error-prone, especially in bulk. [READ MORE ABOUT THE PROJECT](./docs-template-output-generation.md)

We want a system that:

1. Converts an uploaded **DOCX** into a reusable **template** by identifying editable fields.
2. Supports **single generation** (form-fill → DOCX/PDF download).
3. Supports **bulk generation** via **Excel/Google Sheet** rows.

### **Task (No coding)**

Submit a **proposal** for building this system using GenAI (OpenAI/Gemini) for “template field detection” and “field schema generation”. We want a practical design, not code.

### Your Solution for problem 3:

### Proposal (Using GenAI for Field Detection + Schema Generation)

---

# 1. Goal

Build a system that:

1. Converts uploaded DOCX into a reusable structured template
2. Uses GenAI to detect editable fields
3. Generates a structured field schema
4. Supports:

   * Single document generation
   * Bulk generation via Excel / Google Sheet
5. Preserves original formatting
6. Provides reliable error reporting

---

# 2. High-Level Architecture

```text id="kq4nzy"
DOCX Upload
    ↓
Text + Structure Extractor
    ↓
LLM Field Detection
    ↓
Field Schema Generator (JSON)
    ↓
User Review & Edit Mapping
    ↓
Saved Template Metadata
    ↓
-----------------------------------
Single Mode      |     Bulk Mode
Form Input       |     Excel/Sheet Upload
        ↓                 ↓
Validation Engine (Row-wise)
        ↓
DOCX Render Engine
        ↓
Optional PDF Conversion
        ↓
ZIP + Report Generator
```

---

# 3. Step 1 — DOCX Parsing

We extract:

* Paragraph text
* Table cells
* Header/footer content
* Text runs

Convert into structured representation:

```json id="s3w5x1"
{
  "paragraphs": [...],
  "tables": [...],
  "headers": [...],
  "footers": [...]
}
```

This structured text is sent to the LLM for analysis (not the raw binary DOCX).

---

# 4. Step 2 — GenAI Field Detection

You are analyzing the structured text extracted from a Word document.

Your task:
Identify fields that are likely to change across different versions of this document (e.g., name, date, salary, address, ID).

Rules:
- Extract only variable entities.
- Do NOT extract static branding elements (company name, logo, fixed addresses).
- Do NOT invent fields not present in the document.
- Consolidate duplicate occurrences into one field.
- Assign field_type from: ["text", "number", "date", "currency", "id"].
- Return strictly valid JSON following the schema.

Return only JSON.
---

## Field Detection Prompt (Zero-Shot)

```text
You are analyzing the structured text extracted from a Word document.

Your task:
Identify fields that are likely to change across different versions of this document (e.g., name, date, salary, address, ID).

Rules:
- Extract only variable entities.
- Do NOT extract static branding elements (company name, logo, fixed addresses).
- Do NOT invent fields not present in the document.
- Consolidate duplicate occurrences into one field.
- Assign field_type from: ["text", "number", "date", "currency", "id"].
- Return strictly valid JSON following the schema.

Return only JSON.
```

---

## Schema Validation Rules

Before saving schema:

* `field_name` must be alphanumeric + underscore only
* No duplicate field names
* `field_type` must match predefined enum
* At least one field required to save template

This strengthens schema robustness score significantly.

---
## LLM Output Schema (Strict)

```json id="9mnv8p"
{
  "fields": [
    {
      "field_name": "CandidateName",
      "detected_text": "Ravi Sharma",
      "field_type": "text",
      "required": true,
      "description": "Name of the candidate"
    },
    {
      "field_name": "OfferDate",
      "detected_text": "12 January 2026",
      "field_type": "date",
      "required": true
    }
  ],
  "optional_blocks": [
    {
      "block_name": "BonusSection",
      "trigger_field": "BonusAmount"
    }
  ]
}
```

Rules enforced in prompt:

* Only extract fields likely to vary per document
* Do NOT mark company name/logo as editable
* Do NOT invent fields not present
* Return valid JSON only

---

# 5. User Review & Field Confirmation

User sees suggested fields.

User can:

* Rename fields
* Change type
* Mark required/optional
* Add missing field manually

Final schema stored:

```json id="z8af2m"
{
  "template_id": "offer_letter_v1",
  "fields": [
    {
      "name": "CandidateName",
      "type": "text",
      "required": true
    },
    {
      "name": "OfferDate",
      "type": "date",
      "required": true,
      "format": "DD-MM-YYYY"
    }
  ]
}
```

This becomes the canonical template metadata.

---

# 6. Single Document Generation

Flow:

1. Auto-generate form from schema
2. User fills fields
3. Validation:

   * Required fields present
   * Type matches
   * Date format valid
   * Currency numeric
4. Replace placeholders in DOCX
5. Output:

   * DOCX
   * Optional PDF

Formatting preserved because:

* We modify XML text runs only
* We do not reconstruct document

---

# 7. Bulk Generation (Excel / Google Sheet)

## Spreadsheet Template

System auto-generates column headers:

| CandidateName | OfferDate | Salary |

Each row = one document.

---

# 8. Bulk Processing Strategy

Critical requirement:
One bad row must NOT stop entire job.

Processing model:

```text id="0pkcxy"
For each row:
    Validate row
    If valid:
        Render DOCX
        Convert to PDF (if requested)
        Save file
        Mark success
    Else:
        Record error
Continue next row
```

---

# 9. Bulk Report Schema

```json id="2mtv7s"
{
  "template_id": "offer_letter_v1",
  "total_rows": 200,
  "success_count": 192,
  "failed_count": 8,
  "errors": [
    {
      "row_number": 14,
      "field": "OfferDate",
      "error": "Invalid date format"
    }
  ]
}
```

Returned along with ZIP bundle.

---

# 10. File Naming Strategy

Template-based naming:

```text id="i2xg7r"
<CandidateName>_<TemplateName>_<OfferDate>.pdf
```

Rules:

* Sanitize special characters
* Trim long filenames
* Fallback to unique ID if missing field

---

# 11. Handling Ambiguity in Field Detection

Possible ambiguity:

* Company name mistaken as editable
* Static addresses marked as dynamic
* Salary mentioned twice

Mitigation:

1. LLM instructed to:

   * Only extract variable entities
   * Ignore static branding elements
2. Mandatory human confirmation step
3. Duplicate field consolidation

This prevents incorrect schema.

---

# 12. Large Batch Reliability

For hundreds/thousands of rows:

* Stream processing (no full sheet in memory)
* Background job queue
* Chunk processing (e.g., 100 rows per batch)
* Retry PDF conversion once
* Continue on row failure

---

# 13. Security

* Encrypted storage of templates
* Temporary document cleanup
* OAuth for Google Sheets
* Per-user template isolation
* No cross-tenant access

---

## Problem 4: Architecture Proposal for 5-Min Character Video Series Generator

We want to build a system that helps a user create a short video series (around **5 minutes per episode**) using predefined characters. The user defines characters (image + personality) and relationships once, then provides a short story/situation for an episode. The system outputs a complete episode package and optionally a final video. [READ MORE ABOUT THE PROJECT](./char-based-video-generation.md)

### **Task**

Create a **small, clear architecture proposal** (no code, no prompts) describing how you would design and build this system.

### Your Solution for problem 4:
Good.
This one must be **small, clear, and architectural**. No long essays. No prompt details. Clean system thinking.

---

# ✅ PROBLEM 4

## Architecture Proposal for 5-Min Character Video Series Generator

---

# 1. Goal

Build a system that allows a user to:

1. Define characters once (visual + personality + relationships)
2. Reuse them across episodes
3. Generate new ~5-minute episodes from short prompts
4. Maintain visual + behavioral consistency
5. Produce a production-ready episode package (script + assets) and optionally render final video

---

# 2. High-Level Architecture

```text id="p1x7az"
Series Bible Setup
        ↓
Character & World Store (Persistent DB)
        ↓
Episode Prompt Input
        ↓
Story Engine
        ↓
Scene Planner (Duration Control)
        ↓
Asset Generator
   ├── Script
   ├── Storyboard Plan
   ├── Visual Prompts
   ├── Voice Plan
        ↓
Rendering Engine (Optional)
        ↓
Final 5-Min Episode
```

---

# 3. Core Components

---

## 3.1 Series Bible Module (Persistent Layer)

Stores structured character data:

```json id="f4m8rt"
{
  "characters": [
    {
      "name": "Arjun",
      "visual_reference": "image_id",
      "traits": ["optimistic", "impulsive"],
      "speaking_style": "fast, energetic",
      "behavior_rules": ["avoids conflict", "jokes under stress"]
    }
  ],
  "relationships": [
    {
      "from": "Arjun",
      "to": "Meera",
      "type": "best_friends"
    }
  ],
  "world": {
    "setting": "modern urban city",
    "tone": "slice-of-life"
  }
}
```

This becomes the canonical source of truth for all episodes.

---

## 3.2 Episode Input Module

User provides:

* Situation / conflict
* Characters to include (subset allowed)
* Tone (comedy, drama, motivational, etc.)
* Ending goal
* Language
* Format (9:16 / 16:9)

---

# 4. Story Engine (Multi-Stage Generation)

To maintain control and duration accuracy, generation is divided into stages:

---

## Stage 1 – Episode Outline

* Generate 5–7 scenes
* Define scene goal
* Assign estimated duration per scene
* Ensure total runtime ≈ 300 seconds

Output example:

```json id="q7b2hk"
{
  "scenes": [
    {
      "scene_id": 1,
      "summary": "Arjun misunderstands a message at work",
      "estimated_duration_sec": 45
    }
  ]
}
```

---

## Stage 2 – Scene-Level Script Generation

For each scene:

* Generate dialogues aligned to personality rules
* Respect relationship constraints
* Include action descriptions
* Keep word count aligned with time estimate

---

# 5. Duration Control Mechanism

To maintain ~5 minutes:

* Estimate speech speed (≈150 words per minute)
* Calculate scene length based on dialogue word count
* Expand or trim scenes automatically
* Target range: 280–320 seconds

If outside range → adjust scene length.

---

# 6. Consistency Enforcement

Consistency maintained at three levels:

1. **Visual Locking**

   * Fixed character reference image
   * Stable base visual prompt
   * Consistent styling per episode

2. **Personality Locking**

   * Inject character traits and behavior rules during script generation
   * Prevent sudden personality shifts

3. **Relationship Validation**

   * Validate interactions against defined relationships
   * Flag contradictions (e.g., rivals acting friendly without narrative arc)

---

# 7. Asset Generation Layer

For each episode, generate:

---

## 7.1 Script (Scene-by-Scene)

* Dialogue
* Action notes
* Scene transitions

---

## 7.2 Storyboard / Shot Plan

```json id="u3mn0p"
{
  "scene": 1,
  "shots": [
    {
      "camera": "medium shot",
      "description": "Arjun pacing in office hallway"
    }
  ]
}
```

---

## 7.3 Visual Asset Prompts

* Background description
* Character appearance reference
* Mood and lighting notes

---

## 7.4 Audio Plan

* Voice lines per character
* Assigned voice profile
* Background music cue
* Sound effects

---

# 8. Rendering Engine (Optional)

Two modes:

### Mode A – Production Package Only

Output:

* Script
* Scene breakdown
* Visual prompts
* Audio plan

User renders externally.

### Mode B – Auto Render

```text id="k2v9dm"
TTS Generation
    ↓
Character + Background Visual Generation
    ↓
Scene Assembly (Timeline Engine)
    ↓
Music + Effects Layer
    ↓
Final MP4 Export
```

Supports:

* 9:16 (Reels/Shorts)
* 16:9 (YouTube)

---

# 9. Iteration & Edit Flow

System supports:

* Regenerating a single scene
* Changing episode tone
* Swapping character subset
* Editing dialogues without regenerating full episode

This modular design prevents full reruns.

---

# 10. Handling Constraints

| Constraint               | Solution                           |
| ------------------------ | ---------------------------------- |
| Character consistency    | Persistent structured Series Bible |
| Relationship enforcement | Validation layer                   |
| 5-minute duration        | Scene-level duration control       |
| Partial cast             | Dynamic character injection        |
| Easy iteration           | Scene-based modular generation     |


# 11. Episode Metadata & Versioning

Each episode stores:

```json
{
  "episode_id": "ep_01",
  "series_version": "v1.0",
  "characters_used": ["Arjun", "Meera"],
  "duration_sec": 298,
  "status": "generated"
}
```

* Series Bible is versioned.
* If characters are edited later, old episodes remain reproducible.
* Allows rollback to previous character configurations.

---

# 12. Failure Handling

* If rendering fails → retain script + asset package.
* Allow re-render without regenerating script.
* If TTS fails for one character → retry only that audio segment.
* If total duration exceeds limit → auto-trim non-critical dialogue.

  This ensures production reliability
---



