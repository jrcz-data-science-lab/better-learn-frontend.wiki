## Teacher uploads a file

* Frontend (React) sends PPT/PDF to backend (Python API).

## Backend extracts text

* Extract text using python-pptx (for PPTX) or pdfminer.six / pypdf (for PDF).

## Quiz generation

* Backend sends extracted text to GPT API with a structured prompt.

* GPT returns JSON-formatted quiz questions.

* Backend validates JSON with Pydantic and stores it.

## Teacher reviews

* Frontend displays generated questions.

* Teacher can edit, delete, add, reorder questions.

* Teacher clicks “Publish” to finalize.

## Students take the quiz

* Students open the quiz page and submit answers.

* Frontend sends answers to backend.

* Backend auto-grades using stored correct answers.

## Results and analytics

* Students see their own score + feedback.

* Teachers see class statistics:

> Average score

> Hardest questions

> Most common wrong answers

> Completion rate

#  Tech Choices
## Frontend

* React (UI)

* Tailwind CSS (styling)

## Backend

* FastAPI (typed, fast, great docs)
* (Alternative: Flask for simplicity)

* python-pptx (PPTX text extraction)

* pdfminer.six / pypdf (PDF text extraction)

* OpenAI Python SDK (LLM integration)

## File Storage

* SQLite (lightweight database for questions, answers, and analytics)