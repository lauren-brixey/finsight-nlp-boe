# **Uncovering Risk in Bank Earnings Calls**

### Using NLP to detect early warning indicators of risk in Q&A transcripts 
*Cambridge Data Science & AI Accelerator — Team Project*  
*In collaboration with the Bank of England*

---

## Overview

This project investigates how **Natural Language Processing (NLP)** can help financial regulators, such as the **Prudential Regulation Authority (PRA)**, identify **evasive communication** and **early warning signals of risk** in banks’ quarterly **earnings call Q&A transcripts**.

Traditional financial reports capture key figures, but they often miss subtle linguistic cues including tone, sentiment, of evasiveness that may signal emerging issues.  
This proof-of-concept demonstrates how NLP can turn language into an actionable risk signal, providing **data-driven insights** to support supervisory review.

---

## Project Pipeline

The project follows a modular pipeline, implemented across five Jupyter notebooks:

1. **`extract_transcripts.ipynb`**  
   - Extracts and structures Q&A transcripts from J.P. Morgan and HSBC quarterly reports.  
   - Converts raw PDF data into analysable text format.
  
2. **`topic_modelling.ipynb`**  
   - Groups Q&A exchanges into dominant discussion themes (e.g., Capital Adequacy, Costs & Efficiency).  
   - Supports mapping of linguistic behaviour to PRA risk categories.
  
3. **`sentiment_analysis.ipynb`**  
   - Evaluates sentiment and tone across Q&A exchanges.  
   - Identifies changes linked to specific supervisory risk areas. 

4. **`evasion_detection.ipynb`** *(Developed by Lauren Brixey)*  
   - Detects evasive responses using both rule-based and transformer-based methods.  
   - Models include **DeBERTa**, **RoBERTa**, and a **rule-based baseline** assessing semantic similarity, missing numerical answers, and evasive phrasing.  
   - Incorporates an NLI-based approach, scoring each Q&A pair against direct and evasive hypotheses.  

5. **`summarisation.ipynb`**  
   - Produces concise summaries of all three model outputs for 2025 Q1 and Q2.
   - Identify and reports key Q3 'watchouts'.  


![Project Overview](reporting/presentation/pipeline_diagram.png)
#### *Figure 1: NLP pipeline for detecting evasive communication in bank Q&A transcripts.*
---

## Repository Structure
```
├── data/
│   ├── raw/                # Original transcripts and source PDFs
│   ├── intermediate/       # Cleaned and structured Q&A data
│   └── processed/          # Model-ready datasets (HSBC & JPM)
│
├── notebooks/
│   ├── extract_transcripts.ipynb
│   ├── evasion_detection.ipynb
│   ├── sentiment_analysis.ipynb
│   ├── topic_modelling.ipynb
│   └── summarisation.ipynb
│
├── reporting/
│   ├── presentation/       # Final presentation slides
│   ├── report/             # Written report (PDF)
│   └── coding_outputs/     # Model predictions and evaluation results
│
└── README.md
```
---

## How It Works

1. **Data Extraction** — PDF transcripts are converted into structured Q&A pairs.  
2. **Preprocessing** — Questions and answers are cleaned, segmented, and tagged with metadata (bank, quarter, PRA category).  
3. **Evasion Detection** — Each Q&A pair is scored for evasiveness using:  
   - Rule-based heuristics (e.g., missing numerical answers, vague phrasing).  
   - Pre-trained transformer models (DeBERTa, RoBERTa) in **zero-shot or fine-tuned NLI** mode.  
4. **Sentiment & Topic Analysis** — Emotional tone and dominant themes are analysed to contextualise evasive responses.  
5. **Summarisation & Reporting** — Findings are aggregated into summaries and visual outputs highlighting risk areas and trends over time.

---

## My Contributions

**Lauren Brixey — Team Lead**  
- Led the team across both technical and organisational aspects.  
- Developed the **Evasion Detection module** (rule-based and transformer models).  
- Authored the **final report** and **presentation**, synthesising insights from all components.  
- Coordinated version control, integration of results, and overall project direction.

---

## Key Insights

- **DeBERTa** achieved the highest recall for evasive responses (approximately 69%).  
- Evasiveness was concentrated in **Capital Adequacy** and **Costs & Efficiency** categories.  
- **RoBERTa** performed best for ranking, helping surface likely evasions for review.  
- The pipeline demonstrates scalable, language-based risk monitoring to support faster, data-driven supervision.

---

## Tools & Technologies

- **Languages & Libraries:** Python, pandas, scikit-learn, Hugging Face Transformers  
- **Models:** DeBERTa, RoBERTa 
- **Techniques:** NLI, Sentiment Analysis, Topic Modelling, Summarisation  
- **Visualisation:** matplotlib, seaborn  

---

## Future Improvements

- Expand to multi-bank and multi-year datasets for trend analysis.  
- Fine-tune models on domain-specific financial corpora.  
- Integrate structured financial metrics with linguistic indicators.  
- Develop an interactive dashboard for supervisors and analysts.

---

## Acknowledgements

Project completed as part of the **University of Cambridge Data Science & AI Career Accelerator** in collaboration with the **Bank of England**.  

Special thanks to mentors and peers for feedback and collaboration throughout development.
