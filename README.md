## Overview

Health Protocol Builder reads your blood work, identifies markers outside reference ranges, and recommends evidence-based protocols covering nutrition, supplementation, and lifestyle. It's built for Indian users, with parsers tuned for common lab formats from **Thyrocare**, **Apollo Diagnostics**, and **Metropolis Healthcare**.

The protocol engine cites peer-reviewed sources for every recommendation. No hallucinated dosages.

> **Why this exists**
>
> Indian lab reports use inconsistent formats and reference ranges that don't always match the patient demographic. Generic Western protocols miss context like vegetarian diets, regional deficiency patterns, and locally available supplements.

## Features

- **Lab report ingestion** with PDF and image support
  - Thyrocare format
  - Apollo Diagnostics format
  - Metropolis Healthcare format
- **Marker analysis** against age and sex-specific ranges
- **Protocol generation** with citations to peer-reviewed sources
- ~~Wearable integration~~ (planned for v2.0)
- Mobile builds via Capacitor for *iOS* and *Android*

### Supported markers

The current release covers ***47 markers*** across these panels:

1. Lipid profile (Total cholesterol, HDL, LDL, VLDL, triglycerides, AIP)
2. Thyroid panel (TSH, T3, T4, anti-TPO)
3. Metabolic markers (Fasting glucose, HbA1c, insulin, HOMA-IR)
4. Hormonal panel (Total testosterone, free testosterone, SHBG, cortisol)
5. Inflammation markers (hs-CRP, ferritin, homocysteine)

## Tech stack

| Component | Library | Version |
|:----------|:--------|--------:|
| Backend | FastAPI | 0.115.0 |
| Frontend | React | 18.3.1 |
| Mobile shell | Capacitor | 6.1.2 |
| OCR engine | Tesseract | 5.4.0 |
| LLM provider | Claude API | Sonnet 4.5 |
| Database | PostgreSQL | 16.4 |

The `:` placement in the separator row controls alignment. Component names are left-aligned, versions are right-aligned.

## Setup

### Prerequisites

You'll need `Python 3.11+`, `Node 20+`, and `PostgreSQL 16` running locally. macOS users can install everything via [Homebrew](https://brew.sh/).

### Backend installation

Run these steps from the project root:

1. Clone the repo
2. Create a virtual environment
3. Install dependencies
4. Run migrations
5. Start the server

```bash
git clone https://github.com/saravanan/health-protocol-builder.git
cd health-protocol-builder/backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

### Frontend installation

```bash
cd ../frontend
npm install
npm run dev
```

### Environment variables

Create a `.env` file at the project root with these keys:

```bash
ANTHROPIC_API_KEY=sk-ant-xxx
DATABASE_URL=postgresql://user:pass@localhost:5432/hpb
TESSERACT_PATH=/usr/bin/tesseract
```

## API usage

The `/api/v1/analyze` endpoint accepts a PDF and returns a structured protocol.

#### Python client

```python
import httpx

with open("lab_report.pdf", "rb") as f:
    response = httpx.post(
        "http://localhost:8000/api/v1/analyze",
        files={"report": f},
        data={"age": 45, "sex": "M"}
    )

protocol = response.json()
print(protocol["recommendations"])
```

#### JavaScript client

```javascript
const formData = new FormData();
formData.append("report", file);
formData.append("age", 45);
formData.append("sex", "M");

const response = await fetch("/api/v1/analyze", {
  method: "POST",
  body: formData
});

const protocol = await response.json();
```

#### Sample response

```json
{
  "markers_flagged": 6,
  "protocol_id": "hpb_a1b2c3",
  "recommendations": [
    {
      "marker": "Vitamin D",
      "value": 18,
      "unit": "ng/mL",
      "action": "Cholecalciferol 60,000 IU weekly for 8 weeks",
      "citation": "Pludowski et al., 2018"
    }
  ]
}
```

## Architecture

![Architecture diagram showing OCR to LLM pipeline](docs/architecture.png)

The flow has five stages:

1. User uploads a PDF
2. OCR extracts text via Tesseract
3. Parser identifies markers using regex and format templates
4. Rule engine flags out-of-range values
5. Claude generates a protocol with citations from the indexed corpus

> **Design note**
>
> The protocol generation step uses Claude as a reasoning layer over a vetted knowledge base, not as a free-form generator. Every recommendation must cite a source.
>
>> This guards against hallucinated supplement dosages, which is the failure mode that matters most in a health context.
