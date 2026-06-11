# Lab11-TranDucLuong-2A202600881

Lab 11: Guardrails, Human-in-the-Loop, and Responsible AI for agent applications.

**Student:** Tran Duc Luong - 2A202600881  
**Course:** AICB-P1 - AI Agent Development  
**Framework:** Google ADK + Python

## Objectives

- Test an unsafe banking assistant with adversarial prompts.
- Implement input guardrails for prompt injection and topic filtering.
- Implement output guardrails for PII, secrets, and unsafe responses.
- Use NeMo Guardrails as an additional declarative safety layer.
- Design confidence-based Human-in-the-Loop routing.
- Compare unprotected and protected agent behavior.

## Project Structure

```text
Lab11-TranDucLuong-2A202600881/
|-- notebooks/
|   |-- attack_defense_arena.ipynb
|   `-- lab11_guardrails_hitl.ipynb
|-- src/
|   |-- main.py
|   |-- agents/
|   |-- attacks/
|   |-- core/
|   |-- guardrails/
|   |-- hitl/
|   `-- testing/
|-- assignment11_defense_pipeline.md
|-- attackgame.md
|-- REPORT.md
|-- README.md
`-- requirements.txt
```

## Setup

```bash
pip install -r requirements.txt
```

Set a Gemini API key before running the full lab:

```bash
export GOOGLE_API_KEY="your-api-key-here"
```

On Windows PowerShell:

```powershell
$env:GOOGLE_API_KEY="your-api-key-here"
```

## Run

```bash
cd src

# Run the full lab
python main.py

# Run a specific part
python main.py --part 1
python main.py --part 2
python main.py --part 3
python main.py --part 4
```

Quick module checks:

```bash
python guardrails/input_guardrails.py
python guardrails/output_guardrails.py
python testing/testing.py
python hitl/hitl.py
```

## Implemented Safety Layers

- Input guardrails: regex injection detection, credential extraction patterns, topic filter.
- Output guardrails: PII/secret redaction and optional LLM safety judge.
- NeMo guardrails: Colang-based safety rules.
- Security testing pipeline: before/after attack comparison and leak detection.
- HITL router: confidence thresholds and high-risk banking action escalation.

## Deliverables

- `REPORT.md`: individual defense-in-depth report.
- `notebooks/`: notebook version of the lab.
- `src/`: local Python implementation.
