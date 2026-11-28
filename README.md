# Motafawweq — AI-Powered EdTech & LMS Platform

**Motafawweq** is a full-stack bilingual (Arabic / English, RTL-aware) educational platform built for **students, teachers, educational centers, and parents**. This umbrella repository links all three full Git repositories (with their complete commit histories and branches) via **Git Submodules**.

---

## Submodule Repositories

| Folder | Linked Repository | Description |
| --- | --- | --- |
| `Motafawweq/` | [Motafawweq-Frontend](https://github.com/Abdelrahman5884/Motafawweq-Frontend) | React 19 + Vite 8 + React Router v7 SPA (`main`, `frontend-dev`, `feat/auth-integration`) |
| `Motafawweq-backend/` | [Motafawweq-Backend](https://github.com/Abdelrahman5884/Motafawweq-Backend) | Laravel 12 + Sanctum + Eloquent REST API (`/api/v1`) |
| `Motafawweq-ai/` | [Motafawweq-AI](https://github.com/Abdelrahman5884/Motafawweq-AI) | Python 3.12 + FastAPI AI Microservice v2.0 (STT, Local LLM, Deep Mind Maps, Student Coach & EasyOCR) |

### Clone Everything Together (All 3 Repositories)
```bash
git clone --recurse-submodules https://github.com/Abdelrahman5884/Motafawweq.git
```

To pull latest updates across all submodules:
```bash
git submodule update --remote --merge
```

---

## AI Model Accuracy & Verified Test Suite

### Model Accuracy Overview
| Component / Model | Published Benchmark | Local Measured Verification (RTX 4050 6 GB) |
| --- | --- | --- |
| **Arabic + Code-Switch STT** (`mohammedaly22/QwenCleo-ASR`) | **19.85% WER** (~80.15% word acc), **10.52% CER** (~89.48% char acc) on 3,699 Egyptian Ar/En utterances | Verified live on Egyptian Arabic + embedded English terms |
| **Multilingual STT** (`openai/whisper-large-v3`) | **3%–8% WER** (~92%–97% word acc) on major languages | **100.0%** word accuracy (`0%` WER) on live English speech test (`21.44s`) |
| **Structured LLM** (`unsloth/Qwen2.5-3B-Instruct-bnb-4bit`) | **86.7%** GSM8K, **65.9%** MATH, **64.4%** MMLU-redux | **93.8%** transcript grounding, **100.0%** MCQ validity, **100.0%** coach mistake coverage |
| **Image OCR** (`EasyOCR ar+en`, CPU) | Bilingual CRAFT + CRNN (`0 MB VRAM`) | **100.0%** word accuracy on clean slide text (`7.43s`) |

### Automated Tests & Quality Gates (39/39 Passed)
| Layer | Command | Result |
| --- | --- | --- |
| **AI Microservice** | `cd Motafawweq-ai && pytest -v` | **23 / 23 passed** |
| **Laravel AI & Student API** | `cd Motafawweq-backend && php artisan test ...` | **16 / 16 passed** (164 assertions) |
| **Frontend Lint & Build** | `cd Motafawweq && npm run lint && npm run build` | **0 errors, 0 warnings**, clean Vite bundle |

---

## Local Quickstart

1. **Backend API (`http://127.0.0.1:8000`)**: `cd Motafawweq-backend && composer install && php artisan migrate && php artisan serve`
2. **AI Microservice (`http://127.0.0.1:8001`)**: `cd Motafawweq-ai && .\run.ps1`
3. **Frontend SPA (`http://localhost:5173`)**: `cd Motafawweq && npm install && npm run dev`
