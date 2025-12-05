# Open-Source AI Proposal Shortlisting Assistant for Small Public-Good Grants


## Goal
Build and release an open-source tool that ranks small-grant proposals ($1k–$50k) by predicted reviewer score using only narrative text (title + abstract + research plan).

## Plan (March–August 2026)
| Month | Milestone |
|-------|----------|
| 1     | Generate 15k synthetic proposals (Llama-3.1-70B + Claude-3.5) |
| 2–3   | Human-label 600 examples → train SetFit, BGE-M3 retrieval, sentence-BERT + XGBoost, Llama-3-8B/Mistral-7B (QLoRA) |
| 4–5   | Build Gradio/Streamlit demo + multilingual support |
| 6     | Community validation with 6–8 Nepal/Africa reviewers + full release |

## Deliverables (all public, Apache-2.0 / CC-BY-4.0)
- Dataset → https://huggingface.co/datasets/jamesshrestha/proposal-south-2026 
- Trained models (QLoRA adapters)  
- `open-proposal-scorer` pip package  
- Live Gradio demo  
- Methodological brief (arXiv preprint)

## Current status (December 2025)
- Repo & HF dataset page created for AI4PG submission  
- Full dataset upload starts January 2026

License: Apache-2.0 (code) | CC-BY-4.0 (dataset)  
