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

### 1\. Online/Cloud-Based (Already Available Solutions)

**Recommended tools** Use services specialized in video → transcript → AI summary + clip extraction. Top relevant options for local file upload (not just YouTube):

-   NoteGPT (strong bulk & file upload support, student/professional oriented)
-   TurboScribe + manual clip tools
-   ScreenApp / Vizard (upload support, clip generation)
-   Fireflies (more meeting-oriented but accept uploads)
-   Notta (good transcription + summary, upload capable)
-   Clipto AI (strong local file upload, smart summaries, speaker ID, and clip export)
-   Memories.ai (excellent for YouTube/long lectures with mind maps + structured notes)

**Architecture (high-level)**

1.  Upload video file (or folder batch via desktop app/extension if supported).
2.  Cloud pipeline: FFmpeg-like extraction → Whisper / proprietary STT → LLM summary (often GPT-4o / Claude / custom) → key moment detection → auto clip + screenshot export.
3.  Download zip / folder: markdown summary, .mp4 clips (30--90s highlights), .jpg keyframes, timestamps.
4.  Local script (optional Python) to rename / organize outputs per video filename into folders like ./video_notes/title_abc123/.

```mermaid
flowchart LR

    A["Local Folder\n3–4h Videos"] --> B["User Uploads Video\n(or batch via desktop app)"]

    B --> C["Cloud Service\n(NoteGPT / ScreenApp / Vizard / Notta)"]

    subgraph Cloud_Pipeline["Cloud Pipeline"]
        C --> D["Video Processing\nAudio extraction + Keyframe extraction"]
        D --> E["Speech-to-Text\nWhisper / ASR"]
        E --> F["LLM Summary + Key Moment Detection\nGPT-4o / Claude"]
        F --> G["Auto Clip Generation\n+ Screenshot Extraction"]
    end

    G --> H["Download Package\nZIP or per-video folder"]
    H --> I["Local Organization\n./video_notes/{video_id}/"]
    I --> J["Output\nSummary.md\nhighlight_clips/*.mp4\nscreenshots/*.jpg"]
```

**Pros**

-   Fastest time-to-first-result (minutes to tens of minutes per video, depending on length/upload).
-   High-quality summaries (modern multimodal LLMs + tuned prompts reduce hallucination).
-   Built-in speaker detection, timestamps, highlight clips, sometimes mind-maps/slides.
-   Minimal local compute (only upload/download).
-   Zero setup for core logic.

**Cons / Trade-offs**

-   **Privacy**: full video uploaded → cloud (risk for sensitive lectures/trainings).
-   **Cost**: free tiers very limited (e.g., 30 min/month, 3--15 videos/month); realistic bulk = $10--50/month or $0.5--3 per long video.
-   **Control**: limited customization of summary style, clip logic, or schema.
-   **Bulk friction**: many lack true folder-batch; manual per-video or slow queuing.
-   **Offline**: impossible.

**When to choose** Quick pilot / <20 videos / non-sensitive content / want polished output fast without engineering.


### 2\. Build Our Own Using LLM APIs (Hybrid: local media processing + cloud LLM)

**Recommended stack**

-   Local: ffmpeg (extraction), faster-whisper / Insanely Fast Whisper (transcription)
-   Cloud LLM: OpenAI GPT-4o / o1-mini, Anthropic Claude 3.7 Sonnet, Google Gemini 2.0 Flash (all excellent at long-context summarization + structured output)
-   Optional: local vision models for keyframe selection (CLIP / LLaVA)

**Architecture**

1.  **Local pre-processing** (per video, parallelizable):
    -   ffmpeg: extract audio (.wav / .mp3), sample keyframes every 10--30s (.jpg).
    -   Transcribe audio → timed transcript (JSON with timestamps).
2.  **Chunk + summarize (cloud)**:
    -   Split transcript into ~15--25k token chunks.
    -   Prompt LLM zero-shot with strong structured output JSON schema:
        -   overall_summary (markdown)
        -   key_topics (array)
        -   highlights (array: {start_sec, end_sec, description, importance_score})
    -   Post-process: select top-N highlights → ffmpeg cut .mp4 clips + pick middle-frame screenshot.
3.  **Output**: per-video folder
    -   Summary.md (rendered from LLM markdown)
    -   clips/ (named highlight_001.mp4 etc.)
    -   screenshots/ (timestamped .jpg)
    -   raw/ (transcript.json, metadata)

```mermaid
flowchart LR

    A["Local Folder\nLong Videos"] --> B["Local Pre-Processing"]

    subgraph Local_Machine
        B --> C["ffmpeg\nExtract audio (.wav/.mp3)"]
        B --> D["ffmpeg\nSample keyframes every 10-30s (.jpg)"]
        C --> E["Local Transcription\nfaster-whisper / Insanely Fast Whisper"]
        E --> F["Timed Transcript JSON\nwith timestamps"]
    end

    F --> G["Chunking\n15-25k token chunks"]

    G --> H["Cloud LLM API Call\nOpenAI o1-mini / Claude 3.7 / Gemini 2.0\nStructured JSON output"]

    subgraph LLM_Response
        H --> I["overall_summary (markdown)"]
        H --> J["key_sections + highlight_clips array\nstart_sec, end_sec, description, reason"]
    end

    I --> K["Local Post-Processing"]
    J --> K

    subgraph Local_Post_Process
        K --> L["ffmpeg cut highlight clips\nclips/highlight_001.mp4 etc."]
        K --> M["Extract middle-frame screenshots\nscreenshots/"]
        K --> N["Render Summary.md\nOrganize folder structure"]
    end

    N --> O["Final per-video folder\nSummary.md + clips/ + screenshots/ + raw/"]
```

**JSON schema example (robust, passed to LLM response_format)**

JSON

```
{
  "type": "object",
  "properties": {
    "title": {"type": "string"},
    "overall_summary": {"type": "string", "description": "Concise markdown summary, 400--800 words"},
    "key_sections": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "section_title": {"type": "string"},
          "start_time": {"type": "number"},
          "end_time": {"type": "number"},
          "summary": {"type": "string"}
        }
      }
    },
    "highlight_clips": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "start_sec": {"type": "number"},
          "end_sec": {"type": "number"},
          "description": {"type": "string"},
          "reason": {"type": "string"}
        }
      }
    }
  },
  "required": ["overall_summary", "highlight_clips"]
}
```

**Pros**

-   Excellent quality (cloud frontier LLMs + vision if needed).
-   Controllable cost (~$0.5--2 per 4h video, o1-mini/Gemini cheaper).
-   Strong bulk thinking: parallel transcription (local GPU/CPU), queue LLM calls, error retry, consistent naming.
-   Good ambiguity handling: add review step (e.g., output confidence scores → flag low-confidence summaries for human check).
-   Local sensitive parts (audio/video never leave machine).

**Cons**

-   Still sends transcript text to cloud (less risky than full video).
-   Needs scripting (Python + ffmpeg + API client, ~200--400 LOC).
-   Internet + API rate limits for bulk.

**When to choose** Best balance for most teams: high quality, reasonable cost, privacy acceptable, scale to 50--500 videos.


### 3\. Build Fully Offline Using Open-Source Models

**Recommended stack**

-   Transcription: **Whisper large-v3-turbo** or **large-v3** (faster-whisper / whisper.cpp / Distil-Whisper) --- still top accuracy offline.
-   Summarization: **Qwen2.5-72B-Instruct** / **Llama-3.1-70B** / **DeepSeek-V3.2** / **Mistral Large 3** (quantized 4--5 bit, via Ollama / llama.cpp / vLLM / LM Studio).
-   Keyframes/clips: ffmpeg scene detection + CLIP-based diversity scoring (open-clip), or simple uniform + shot-boundary.
-   Optional multimodal: small LLaVA / BakLLaVA for captioning keyframes.

**Architecture**

1.  **Media pipeline** (local):
    -   ffmpeg: audio extract + keyframe sampling (every 5--30s or scene-change).
    -   Whisper → timed .srt / .json transcript.
2.  **LLM pipeline** (local inference):
    -   Chunk transcript (RAG-style or long-context if 128k+).
    -   Same structured prompt + JSON schema as approach 2 (zero-shot works reliably on strong instruct models).
    -   Generate summary + highlight list (with timestamps).
3.  **Post-processing**: ffmpeg cut clips from selected time-ranges, extract middle-frame .jpg.
4.  Organize folder as above + optional HTML report (errors, processing time, confidence).

```mermaid
flowchart TD

    A["Local Folder\n3-4h Videos"] --> B["Local Media Pipeline"]

    subgraph Local_Machine_All_Local
        B --> C["ffmpeg\nExtract audio + sample keyframes / scene detection"]
        C --> D["Offline Transcription\nWhisper large-v3 / faster-whisper / whisper.cpp"]
        D --> E["Timed Transcript (.srt / .json)"]

        E --> F["Chunking or Long-Context\n(if model supports 128k+)"]

        F --> G["Local LLM Inference\nQwen2.5-72B / Llama-3.1-70B / DeepSeek-V3\nquantized 4-5 bit via Ollama / vLLM / llama.cpp"]

        G --> H["Structured Prompt to JSON Output\nsummary + highlight_clips list"]
    end

    H --> I["Post-Processing\n(ffmpeg + scripting)"]

    subgraph Local_Post_Process
        I --> J["Cut selected highlight clips\nclips/*.mp4"]
        I --> K["Extract representative screenshots\nscreenshots/*.jpg"]
        I --> L["Generate Summary.md\n+ folder organization"]
        I --> M["Optional error / confidence report"]
    end

    L --> N["Final Output per video\nSummary.md + clips/ + screenshots/ + raw/"]
    M --> N
```

Measure success via summary ROUGE/BERTScore + human-rated clip relevance

**Pros**

-   **Full privacy** --- everything local, no data leaves machine.
-   **Zero marginal cost** after hardware (run on existing server / workstation with GPU).
-   Full control: custom prompts, review flow (e.g., re-summarize flagged sections), naming rules.
-   Bulk-friendly once scripted (parallel videos on multi-GPU or queue).

**Cons**

-   **Hardware hungry**: 70B model needs ~40--80GB VRAM (A6000 / 2×4090 / H100) or heavy quantization (quality drop). Smaller 7B--13B models (Qwen2.5-7B, Llama-3.2) run on 16--24GB but weaker summaries.
-   **Time**: transcription ~0.3--1× realtime, summarization 5--30 min per video (depending on model/GPU). Bulk of 100 videos = days/weeks without farm.
-   **Quality ceiling** lower than cloud frontier LLMs (more hallucination risk unless using best 70B+).
-   **Setup effort** higher (Docker / Ollama + model download + pipeline glue).

**When to choose** Sensitive content (legal, medical, internal IP), no cloud budget, already have powerful GPU server(s), or long-term bulk where amortized cost matters.

-----------------------------------------------
----------------------------------------------

## Problem 2: **Zero-Shot Prompt to generate 3 LinkedIn Post**

Design a **single zero-shot prompt** that takes a user’s persona configuration + a topic and generates **3 LinkedIn post drafts** in **3 distinct styles**, each aligned to the user’s voice and constraints. The output must be structured so the app can: show 3 drafts to the user. Assume we are consuming **OpenAI API / Gemini API** with **one prompt call** (no fine-tuning). Your prompt must reliably produce valid, structured output. [READ MORE ABOUT THE PROJECT](./linkedin-automation.md)

**TASK:** Write a prompt that can work.

### Your Solution for problem 2:

```{ "persona": { "background": "You are a seasoned AI researcher with 10+ years in machine learning, specializing in natural language processing. Founder of an AI startup. Passionate about ethical AI.", "tone": "Professional yet approachable, insightful, optimistic.", "language_preferences": "Clear, concise English. Use industry jargon appropriately. Avoid slang.", "guidelines": { "dos": ["End with a question to encourage engagement", "Include relevant hashtags", "Keep posts under 300 words"], "donts": ["No self-promotion pitches", "Avoid controversial topics", "No emojis unless fitting naturally"] } }, "topic": "The impact of large language models on content creation", "context": "Focus on benefits for marketers", "audience": "Marketing professionals", "goal": "Spark discussion on AI tools" }```

You are a LinkedIn post generator. Your task is to create 3 distinct LinkedIn post drafts based on the provided persona and topic. Each draft must strictly adhere to the user's background, tone, language preferences, and do/don't guidelines. The posts should be LinkedIn-ready: engaging, professional, and optimized for the platform.

The 3 distinct styles are:

1.  Concise Insight: Short, punchy, fact-based analysis with key takeaways.
2.  Story-Based: Narrative-driven, starting with a personal anecdote or hypothetical scenario, leading to broader insights.
3.  Actionable Checklist: Structured as a list of steps or tips, practical and easy to implement.

Ensure the styles are meaningfully different but all maintain the core persona. Do not change the voice or violate guidelines.

Output ONLY a valid JSON object with this exact structure: 

```{ "drafts": [ { "style": "Concise Insight 120-220 words", "post": "The full text of the post here." }, { "style": "Story-Based 220-300 words", "post": "The full text of the post here." }, { "style": "Actionable Checklist", "post": "The full text of the post here." } ] }```

Do not add any extra text, explanations, or markdown outside the JSON. Ensure the JSON is parseable and posts are complete.

--------------------------------------------------
--------------------------------------------------

## Problem 3: **Smart DOCX Template → Bulk DOCX/PDF Generator (Proposal + Prompt)**

Users have many Word documents that act like templates (offer letters, certificates, invoices, contracts). They repeatedly change only a few fields (name, date, amount, address, role, etc.). Doing this manually is slow and error-prone, especially in bulk. [READ MORE ABOUT THE PROJECT](./docs-template-output-generation.md)

We want a system that:

1. Converts an uploaded **DOCX** into a reusable **template** by identifying editable fields.
2. Supports **single generation** (form-fill → DOCX/PDF download).
3. Supports **bulk generation** via **Excel/Google Sheet** rows.

### **Task (No coding)**

Submit a **proposal** for building this system using GenAI (OpenAI/Gemini) for “template field detection” and “field schema generation”. We want a practical design, not code.

### Your Solution for problem 3:

### Overall Architecture

1.  **Frontend** (web app --- React/Vue or Streamlit/Gradio for MVP)
    -   Upload DOCX template
    -   Single/bulk mode selector
    -   Form for single fill
    -   Google Sheet link / Excel upload for bulk
    -   Preview + download (DOCX/PDF/ZIP)
    -   Generation report UI
2.  **Backend** (Python + FastAPI)
    -   Secure file handling (temp storage, user isolation)
    -   Template storage (DB: PostgreSQL / SQLite + S3-like for files)
    -   Google OAuth for Sheet access (or file upload)
3.  **Core Libraries (non-AI parts)**
    -   **Template rendering**: docxtpl (Jinja2-based, preserves tables, styles, headers/footers, images, signatures perfectly) --- gold standard for this use-case.
    -   **Alternative / fallback**: python-docx + custom replacement, or mailmerge if legacy merge fields exist.
    -   **PDF conversion**: libreoffice headless (best fidelity), or docx2pdf / weasyprint after HTML export.
    -   **Excel/Sheet handling**: pandas + gspread (for Google Sheets) or openpyxl.
    -   **ZIP + naming**: standard zipfile, filename template e.g. {FirstName}_{LastName}_{TemplateName}_{YYYYMMDD}.pdf.
4.  **GenAI Integration** --- only for **template analysis** (field detection + schema suggestion)

### Workflow with GenAI Role

#### Step 1: Template Creation / Field Detection (GenAI-heavy, one-time per template)

-   User uploads DOCX.
-   Backend:
    1.  Convert DOCX → images (one per page) using pdf2image or docx2pdf intermediate + poppler. → Or extract text + structure using python-docx (paragraphs, tables, runs, content controls if present).
    2.  Send to multimodal LLM (Gemini 2.5 Pro / 3 Flash (excellent document understanding, large context, strong on tables/forms/PDFs/DOCX images) or GPT-5 / GPT-4.5 variants, or Qwen2.5-VL / GLM-4.5V for open/cheaper multimodal):
        -   Images (pages) + extracted plain text fallback.
        -   Strong zero-shot / few-shot prompt asking to:
            -   Identify all likely fillable fields (blanks, underscores, [ brackets ], {{jinja}}, MERGEFIELD, highlighted text, content controls, etc.).
            -   Infer semantic field names (e.g. "John Doe" → full_name, "01/04/2025" → start_date, "₹50,000" → salary_amount).
            -   Suggest types: text, date, currency, number, boolean, multiline.
            -   Detect optional/repeating blocks (e.g. table rows for line items).
            -   Output structured JSON schema.
-   User reviews/edits suggested fields in UI (drag-drop rename, set type, mark optional).
-   Save template:
    -   Replace detected placeholders with **Jinja2 syntax**{{ field_name }} (using docxtpl logic --- it handles placement inside tables/headers perfectly).
    -   Store: original DOCX + modified Jinja DOCX + JSON schema (fields + types + display names).

#### Step 2: Single Generation

-   Select template → UI shows form fields from schema (text inputs, date pickers, currency with symbol).
-   On submit:
    -   docxtpl.render(context) where context = {field_name: user_value, ...}
    -   Save rendered DOCX
    -   Convert to PDF (libreoffice headless recommended --- preserves layout 99%+).
    -   Download both or chosen format.

#### Step 3: Bulk Generation

-   System generates Excel template (.xlsx) from schema: columns = field names + extra metadata columns (e.g. output_filename_suffix).
-   User fills (or links Google Sheet).
-   Upload / connect Sheet → backend reads rows with pandas / gspread.
-   For each valid row:
    -   Validate required fields, type checks (date parse, number, etc.).
    -   Render with docxtpl → DOCX
    -   Convert to PDF
    -   Name file using template e.g. {Candidate_Name}_Offer_Letter_{{Issue_Date}}.pdf
-   Collect all files → ZIP
-   Generate report CSV/JSON: row number, status (success/error), error message, output filename.
-   Handle failures gracefully (continue on invalid row, log reason).
-   Field detection accuracy after user review

### GenAI Prompt for Field Detection (Zero-Shot, Structured Output)

Use this prompt with **response_format={"type": "json_object"}** (OpenAI) or equivalent in Gemini.

text

```
You are an expert at analyzing Word document templates to identify fillable fields for automation.

Given the content of a DOCX template (provided as page images + extracted text), your task is to:

1. Detect all placeholders / blanks / variables that should be replaced per document:
   - Common patterns: [Name], {{name}}, «MERGEFIELD Name», ____________, [Date: dd/mm/yyyy], etc.
   - Also infer from context: underlined blanks, different font/color, content controls, repeated structures.
   - Look for tables with repeating rows (e.g. invoice line items) → suggest repeating block.

2. For each detected field, infer:
   - canonical field_name: snake_case, descriptive (e.g. candidate_full_name, joining_date, package_ctc_inr)
   - display_label: human-friendly (e.g. "Full Name", "Joining Date")
   - field_type: text | date | number | currency | email | phone | multiline | boolean | list (if choices detectable)
   - is_required: true/false (guess from context)
   - example_value: one plausible example from document or inference
   - repeating_block: if part of a list/table (give block_id)

3. Output ONLY valid JSON with this schema:

{
  "detected_fields": [
    {
      "field_name": "string",
      "display_label": "string",
      "field_type": "text|date|number|currency|email|phone|multiline|boolean",
      "is_required": boolean,
      "example_value": "string or null",
      "location_hint": "page X, paragraph Y or table Z",
      "repeating_block_id": "string or null"
    }
  ],
  "repeating_blocks": [
    {
      "block_id": "string",
      "description": "e.g. Invoice line items",
      "fields_in_block": ["array of field_names"]
    }
  ],
  "confidence": 0.0 to 1.0,
  "notes": "Any warnings or suggestions"
}

Do not output any other text. Be conservative --- only suggest clear fields.
```
### Trade-offs & Recommendations (2026 Context)

| Aspect | Pure Rule-Based (python-docx + regex) | GenAI-Assisted (proposed) | Recommendation |
| --- | --- | --- | --- |
| Field detection accuracy | Medium (misses context) | High (semantic understanding) | Use GenAI |
| Cost per template | Free | $0.01--0.10 (images + tokens) | Acceptable |
| Speed | Seconds | 10--60s | Fine for one-time |
| Formatting preservation | Excellent (docxtpl) | Excellent (docxtpl) | Same |
| Bulk reliability | Excellent | Excellent | Same |
| Complex layouts/tables | Good if Jinja placed correctly | Better inference | GenAI wins |
| Optional blocks/lists | Manual setup | Auto-suggest | GenAI wins |

**Suggested stack for MVP**

-   Backend: FastAPI + Celery (for bulk async)
-   Rendering: docxtpl + libreoffice headless (Dockerized)
-   LLM: Gemini 2.0 Flash (cheap, multimodal, good at docs) or GPT-4o
-   Storage: PostgreSQL + MinIO/S3
-   Frontend: React + shadcn/ui

This balances **smart automation** (GenAI for detection) with **reliable, pixel-perfect output** (docxtpl + libreoffice). Start with single generation, add bulk + report later.

----------------------------------
--------------------------------

## Problem 4: Architecture Proposal for 5-Min Character Video Series Generator

We want to build a system that helps a user create a short video series (around **5 minutes per episode**) using predefined characters. The user defines characters (image + personality) and relationships once, then provides a short story/situation for an episode. The system outputs a complete episode package and optionally a final video. [READ MORE ABOUT THE PROJECT](./char-based-video-generation.md)

### **Task**

Create a **small, clear architecture proposal** (no code, no prompts) describing how you would design and build this system.

### Your Solution for problem 4:

### Architecture Proposal for 5-Min Character Video Series Generator

This proposal outlines a modular, AI-orchestrated system for generating consistent 5-minute video episodes based on a reusable "Series Bible." The design emphasizes scalability, character consistency, and user iteration, leveraging 2026-era multimodal AI models (e.g., GPT-4o successors, Gemini 2.0, Claude 3.5+ for scripting; Stable Diffusion variants like SD3 or Flux for visuals; ElevenLabs/Tortoise TTS for audio; and video synthesis tools like Runway Gen-3 or Luma Dream Machine for final rendering). The system is built as a web app with cloud backend, supporting easy setup and rapid episode generation (~10-30 min per episode, depending on compute).

#### Overall Architecture

1.  **Frontend (User Interface)**
    -   Web-based (React/Next.js or Svelte for responsiveness) with intuitive workflows:
        -   Series Bible editor: Drag-drop character images, form fields for traits/relationships, visual previews.
        -   Episode creator: Prompt input, character selector (checkboxes with previews), style/goal dropdowns (e.g., comedy, drama), output prefs (format, language).
        -   Iteration tools: Preview script/storyboard, edit prompts mid-generation, regenerate specific scenes.
        -   Output viewer: Download package (ZIP: script.md, storyboard.pdf, assets folder, video.mp4), play video inline.
    -   Mobile-friendly for 9:16 vertical formats (e.g., TikTok/Reels).
2.  **Backend (Orchestration Layer)**
    -   API server (FastAPI/Python or Node.js) handling requests, authentication, and job queuing.
    -   Asynchronous processing with Celery/RabbitMQ for long-running generations (e.g., video rendering).
    -   Integration with AI APIs: OpenAI/Anthropic/Google for text gen; Hugging Face/Replicate for open-source models.
    -   Consistency enforcers: Embed Series Bible into all AI calls (e.g., as system prompts or RAG context).
3.  **Data Storage**
    -   Database: PostgreSQL/MongoDB for Series Bible (JSON schemas for characters/relationships), user episodes, history.
    -   Asset storage: S3-compatible (AWS S3/MinIO) for images, voices, videos --- versioned for iterations.
    -   Caching: Redis for frequent Bible access during generations.
4.  **AI Pipeline (Core Generation Engine)**
    -   Multi-stage workflow to ensure ~5-min pacing (target 300-400 words script → 4-6 scenes → timed shots).
    -   All stages inject Bible data for consistency (e.g., personality traits dictate dialogue style; relationships influence interactions).

#### Detailed Workflow

1.  **Series Bible Setup (One-Time)**
    -   User inputs: Upload/reference character images (or auto-generate via DALL-E/SD with style prompts).
    -   Backend:
        -   Analyze images with vision models (e.g., CLIP/LLaVA) to extract traits (age, style) if not provided.
        -   Store as structured JSON: e.g., {characters: [{id, image_url, traits: ["witty", "optimistic"], voice_style: "deep male"}, ...], relationships: [{pair: ["char1", "char2"], type: "rivals"}]}, world: {tone: "comedy", locations: ["office"]}.
        -   Optional: Generate consistent voice clones (via TTS APIs) from sample audio or descriptions.
2.  **Episode Generation (Per-Episode)**
    -   User provides: Prompt (e.g., "Characters argue over a project deadline"), selected characters (subset), style/goal (e.g., "motivational ending"), constraints (duration, language).
    -   Pipeline stages (sequential, with user checkpoints for iteration): a. **Script Generation** (Text LLM):
        -   Use long-context LLM to expand prompt into timed script: 4-6 scenes, dialogues aligned to personalities/relationships, pacing for ~5 min (estimate via word count/speech rate).
        -   Output: Markdown script with scenes, dialogues, actions, narration cues.b. **Storyboard/Shot List** (Multimodal LLM + Vision Tools):
        -   Break script into 20-40 shots (e.g., "Close-up on Char1 smiling").
        -   Generate visual prompts per shot: Inject character images for consistency (e.g., via ControlNet/SD Inpainting for pose/expression variations).
        -   Output: PDF storyboard (text + low-res thumbnails via image gen).c. **Visual Assets Creation** (Image/Video Gen):
        -   Per-shot images: Stable Diffusion with LoRA/ControlNet for character consistency (train lightweight LoRA on Bible images if needed).
        -   Backgrounds: Separate gen or reuse from Bible (e.g., consistent office via style transfer).
        -   Output: Folder of PNGs/JPGs, keyed to shots.d. **Audio Plan & Synthesis** (TTS + Audio Tools):
        -   Extract voice lines from script.
        -   TTS generation: Character-specific voices (cloned/consistent models), with emotion tags (e.g., "excited" via prosody control).
        -   Add BGM/SFX cues: Royalty-free libraries (e.g., Epidemic Sound API) matched to style.
        -   Output: WAV/MP3 files per line, timed alignment JSON.e. **Final Video Rendering** (Video Synthesis):
        -   Assemble: Use tools like Runway/Pika for image-to-video (animate stills) or full gen from prompts.
        -   Lip-sync: Integrate with Wav2Lip/SadTalker for realistic mouth movements.
        -   Edit for duration: Auto-trim/pacing with FFmpeg + AI timing (e.g., scene detection).
        -   Output: MP4 video (~5 min, specified aspect ratio).
    -   Bulk/iteration support: Queue multiple episodes; allow regenerating subsets (e.g., "redo scene 3").
3.  **Post-Generation Handling**
    -   Package ZIP: Script, storyboard, assets (images/audio), video.
    -   Logging: Episode history in DB (for series continuity, e.g., reference past events).
    -   Feedback loop: User rates outputs → fine-tune future gens (e.g., via prompt engineering).

#### Key Design Considerations & Trade-offs

-   **Consistency Mechanisms**:
    -   Embed Bible as prefixes in all AI calls; use few-shot examples for dialogue/visuals.
    -   For visuals: Face-locking techniques (e.g., IP-Adapter in SD) to maintain likeness across poses.
    -   For audio: Persistent voice IDs across episodes.
-   **Duration Control**:
    -   Script stage enforces via token limits/word counts (e.g., aim 600-800 tokens).
    -   Video stage uses timing metadata (e.g., speech-to-text duration estimates).
-   **Scalability & Cost**:
    -   Cloud compute: GPU instances (e.g., AWS EC2 with A10G) for image/video gen; serverless (Lambda) for text.
    -   Cost per episode: ~$0.50-2 (API calls + compute); optimize with open-source (e.g., local SD on user GPU for premium users).
    -   Bulk: Parallelize non-dependent stages (e.g., asset gen).
-   **Security & Compliance**:
    -   User data isolation; GDPR for images/voices.
    -   Avoid IP issues: Use licensed models/libraries; warn on generated content ownership.

-   **Trade-offs**

| Aspect | Cloud AI (e.g., Replicate/Runway) | Open-Source Local (e.g., ComfyUI + Ollama) | Recommendation |
| --- | --- | --- | --- |
| Quality/Consistency | High (frontier models) | Good (but setup-heavy) | Cloud for MVP |
| Cost | Higher per use | Lower long-term | Hybrid |
| Speed | 10-20 min/episode | 20-60 min (hardware dependent) | Cloud |
| Customization | API-limited | Full control | Open-source for advanced |
| Privacy | Data sent to providers | Fully local | Offer both options |

**Build Roadmap**: Start with text/script gen (MVP in weeks), add visuals/audio iteratively. Test with sample series (e.g., office comedy). This design ensures reusable, consistent episodes while keeping user input minimal.
