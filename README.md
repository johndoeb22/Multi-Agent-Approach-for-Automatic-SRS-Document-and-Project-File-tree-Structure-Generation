# Automated SRS Generation, Evaluation & Project Structure Generation System

An agentic AI pipeline that converts plain English user requirements into a complete, IEEE 830-compliant Software Requirements Specification (SRS), and further transforms it into a **development-ready project structure** — with iterative self-improvement, multi-metric evaluation, and automated design generation.

> Runs fully locally using **Mistral via Ollama** — no cloud APIs, no data leaves your machine.

---

## 🚀 What It Does

### 🔹 Phase 1: SRS Generation & Evaluation

1. Takes plain English requirements from the user
2. Extracts atomic requirements (Functional & Non-Functional)
3. Retrieves IEEE 830 writing style using RAG
4. Generates a complete IEEE 830 SRS document
5. Evaluates it using 8 quality metrics (Likert 1–5)
6. Iteratively improves the SRS until the **average score** reaches the threshold
7. Detects AI-suggested requirements
8. Exports final SRS as PDF + convergence plot

---

### 🔹 Phase 2: Project Structure Generation

9. Analyzes the generated SRS
10. Selects suitable software architecture
11. Dynamically selects a compatible tech stack
12. Generates a feature-driven project structure
13. Exports a structured design report as PDF

---

## 📂 Project Structure

```
├── main.py
├── agentic_runner.py
├── pdf_exporter.py
├── evaluate_external_srs.py
│
├── modules/
│   ├── llm.py
│   ├── extractor.py
│   ├── generator.py
│   ├── evaluator.py
│   ├── planner.py
│   ├── retriever.py
│   ├── pdf_processor.py
│   └── ai_suggestions.py
│
├── phase2/
│   ├── __init__.py
│   ├── runner_phase2.py
│   ├── system_analyzer.py
│   ├── architecture_selector.py
│   ├── tech_stack_selector.py
│   ├── structure_generator.py
│   └── pdf_generator.py
│
├── data/
│   └── srs_pdfs/
│
├── final_srs.txt
├── final_srs.pdf
├── phase2_output.pdf
├── iteration_logs.json
├── convergence_plot.png
│
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.9+
- Ollama installed

```bash
ollama pull mistral
ollama serve
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

### 🔹 Phase 1

```bash
python main.py
```

### 🔹 Phase 2

After Phase 1 generates `final_srs.txt`:

```bash
python -m phase2.runner_phase2
```

---

## 🧠 How It Works

### 🔹 Phase 1 Pipeline

```
User Input
   ↓
Extraction
   ↓
RAG (Style)
   ↓
SRS Generation
   ↓
Evaluation (8 metrics)
   ↓
Improvement Loop
   ↓
Final SRS + PDF
```

---

### 🔹 Phase 2 Pipeline

```
SRS (Phase 1 output)
        ↓
System Analyzer
        ↓
Architecture Selector
        ↓
Tech Stack Selector
        ↓
Structure Generator
        ↓
PDF Report
```

---

## 🧩 Phase 2 Modules

### 🔹 System Analyzer

Extracts:

- system type
- features
- non-functional requirements
- complexity

---

### 🔹 Architecture Selector

Selects:

- architecture style (layered/monolithic)
- design pattern (MVC)

Avoids overengineering (e.g., microservices for simple systems)

---

### 🔹 Tech Stack Selector

Dynamically selects:

- frontend
- backend
- database
- tools

👉 No fixed stack — inferred using best practices

---

### 🔹 Structure Generator

- Generates feature-driven project structure
- Aligns with architecture + tech stack
- Produces minimal, practical folder hierarchy

---

### 🔹 PDF Generator

Outputs clean report with:

- system analysis
- architecture
- tech stack
- project structure

---

## 🧠 Evaluation Approach (Phase 1)

The generated SRS is evaluated using 8 quality metrics on a Likert scale (1–5):

- correctness
- clarity
- verifiability
- traceability
- completeness
- consistency
- structure compliance
- redundancy

The final score is computed as a simple average across all metrics, ensuring equal importance without bias from weighting.

The system iteratively improves the SRS until the average score reaches the defined threshold.

---

## 📤 Output Files

| File                 | Description              |
| -------------------- | ------------------------ |
| final_srs.pdf        | Phase 1 SRS              |
| final_srs.txt        | SRS text                 |
| phase2_output.pdf    | Project structure report |
| iteration_logs.json  | Evaluation logs          |
| convergence_plot.png | Metric trends            |

---

## 🔬 Research Contribution

This system introduces an end-to-end automated pipeline that bridges:

**Requirements → SRS → Architecture → Tech Stack → Project Structure**

### Key Contributions

- Automated multi-metric evaluation
- Iterative self-improvement loop
- AI-suggested requirement detection
- Dynamic, requirement-driven project structure generation

---

## 📌 Future Work

- Automated Phase 2 evaluation
- Code generation
- Multi-architecture support
- Diagram generation
