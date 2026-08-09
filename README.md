# Class-12th-Physics-tutor-for-a-hackathon
**StarForge 2026 — VoxForge Track**
Route: Learning Out Loud

## Problem

Students preparing for Class 12 Physics often need quick, spoken answers to doubts while studying — without breaking focus to type, search, and read through a textbook. Most AI study tools are text-based, which doesn't match how a student actually asks a quick doubt to a teacher or friend: out loud, and expects an answer back the same way.

## Solution

Physics Voice Tutor lets a student type a Physics question and receive a spoken, conversational answer generated directly from the NCERT Class 12 Physics textbook — not from the model's general knowledge. The system retrieves the exact relevant passage from the textbook before answering, so responses stay grounded in the actual syllabus content.

Voice is core to the experience, not decorative: the entire output is delivered as natural spoken audio, mimicking how a student would get an answer from a real tutor.

## Architecture / Flow

```
Student's question (text)
        │
        ▼
 Embedding model (sentence-transformers)
        │
        ▼
   Qdrant vector search  ──► retrieves the most relevant
        │                    textbook passage
        ▼
  Groq (Llama 3.3 70B)  ──► turns question + passage into
        │                    a clear, spoken-style answer
        ▼
     Rime TTS  ──► converts the answer to natural speech
        │
        ▼
  Audio played back to student (via Gradio web interface)
```

**Components:**
- **Qdrant** — stores the NCERT Class 12 Physics textbook (Part 1) as ~550 chunked, embedded passages; performs semantic retrieval so a question is matched by meaning, not exact keywords
- **Groq (Llama 3.3 70B)** — generates a conversational, spoken-style answer grounded in the retrieved textbook passage
- **Rime** — converts the generated answer into natural-sounding speech; essential to the core experience, not an add-on
- **Gradio** — simple web interface where a student types a question and receives spoken audio back

## Working Proof

- Live demo interface built with Gradio: student types a question, receives a spoken answer
- End-to-end tested with multiple Physics questions (e.g. "What is Ohm's law?", "What is Ampere's circuital law?") — retrieval consistently returns topically correct textbook passages, and generated answers accurately reflect the retrieved content
- Full NCERT Class 12 Physics Part 1 textbook (~550 chunks) successfully embedded and searchable in Qdrant

## Setup & Run Instructions

1. Open `Physics Tutor For Starforge Hackathon.ipynb` in Google Colab
2. Install dependencies (first few cells): `pdfplumber`, `sentence-transformers`, `qdrant-client`, `groq`, `gradio`
3. Add your own API keys where placeholders appear:
   - `RIME_API_KEY` — from [rime.ai](https://rime.ai)
   - Qdrant `url` and `api_key` — from [cloud.qdrant.io](https://cloud.qdrant.io)
   - Groq `api_key` — from [console.groq.com](https://console.groq.com)
4. Upload the NCERT Class 12 Physics PDF(s) to the Colab file panel
5. Run all cells top to bottom — this extracts and chunks the textbook, embeds and uploads chunks to Qdrant, and defines the `ask_physics_tutor()` function
6. Run the final Gradio cell — it prints a live shareable link with the working demo interface

## Limitations

- Currently covers **NCERT Class 12 Physics only** — Chemistry, and Maths are not yet included, though the same pipeline extends directly to them
- Input is **typed text only** — voice input (speech-to-text) is not yet implemented; this is a natural next step
- No conversation memory — each question is answered independently, without recalling earlier questions in the session
- Answer quality depends on retrieval quality — very ambiguous or multi-part questions may retrieve a less relevant passage
- This proves the core pipeline works end-to-end; it has not been tested for production-scale reliability, concurrent users, or adversarial/off-topic input

## Team Contributions

- **Arpit Kumar** — Data pipeline: textbook extraction, chunking, and Qdrant setup and integration
- **Pranjal Singh** — Rime and Groq integration; core `ask_physics_tutor()` pipeline logic
- **Bhumik Trivedi** — Testing, Gradio demo interface, presentation materials

## Built With

- [Rime](https://rime.ai) — Text-to-speech
- [Qdrant](https://qdrant.tech) — Vector search / retrieval
- [Groq](https://groq.com) — LLM inference (Llama 3.3 70B)
- [Gradio](https://gradio.app) — Demo web interface
- Google Colab, Python
