# agentic-spine-mri-demo
A demonstration of an agent-based system for structured spine MRI interpretation. This project simulates how AI agents can orchestrate medical imaging preprocessing, abnormality detection, structured reporting, and audit logging.

# Agentic Spine MRI Analysis (Demo)

An agent-based architecture for structured spine MRI interpretation.

This project demonstrates how autonomous AI agents can coordinate medical imaging workflows — from study ingestion to structured reporting — while preserving auditability and modularity.

> ⚠️ This is a demonstration project using synthetic data.  
> It does not contain proprietary models, datasets, or production code.

---

## Overview

Radiology workflows are highly structured, sequential, and error-sensitive.  
This demo simulates how an agentic system can orchestrate:

- Study validation
- Sequence extraction
- Region identification
- Abnormality detection
- Structured report generation
- Audit logging
- Version tracking

Instead of a monolithic model, the system is composed of independent agents coordinated by an orchestrator.

---

## Architecture
MRI Study Input
↓
Preprocessor Agent
↓
Analyzer Agent
↓
Report Agent
↓
Structured Output (JSON)
↓
Audit Agent (trace logging)

---


Each agent operates independently and communicates through structured data.

---

## Agents

### 1) Preprocessor Agent
- Validates study type and required sequences
- Extracts anatomical region
- Normalizes measurement inputs

### 2) Analyzer Agent
- Applies rule-based abnormality logic (mock logic for demo)
- Detects structured findings
- Assigns severity levels

### 3) Report Agent
- Generates structured radiology output
- Formats technique, findings, and impression sections

### 4) Audit Agent
- Logs every pipeline event
- Produces traceable audit records
- Enables reproducibility and safety monitoring

### 5) Orchestrator
- Coordinates agent execution
- Manages control flow
- Handles exceptions

---

## Project Structure

agentic-spine-mri-demo/
├── agents/
│ ├── orchestrator.py
│ ├── preprocessor_agent.py
│ ├── analyzer_agent.py
│ ├── report_agent.py
│ └── audit_agent.py
├── data/
│ └── sample_mri_study.json
├── outputs/
│ ├── structured_report.json
│ └── audit_log.json
├── demo.py
└── requirements.txt

---

## Example Input and Output (Synthetic Study)

```json
{
  "study_type": "MRI",
  "region": "lumbar",
  "sequences": {
    "sagittal_T2": true,
    "axial_T2": true
  },
  "measurements": {
    "central_canal_diameter_mm": 7,
    "disc_height_loss_percent": 35,
    "listhesis_grade": 1
  }
}


{
  "technique": "Lumbar spine MRI without contrast",
  "findings": [
    { "condition": "Central Canal Stenosis", "severity": "Moderate" },
    { "condition": "Disc Height Loss", "severity": "Moderate" },
    { "condition": "Spondylolisthesis", "severity": "Grade 1" }
  ],
  "impression": "Findings consistent with degenerative lumbar spine disease."
}
