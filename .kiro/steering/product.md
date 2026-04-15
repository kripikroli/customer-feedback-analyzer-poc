# Customer Feedback Analyzer — Product Overview

## Purpose
A proof-of-concept multi-modal customer feedback analysis pipeline that ingests text reviews, product images, customer service call recordings, and survey responses — then validates, processes, and analyzes them using AWS AI/ML services and Amazon Bedrock (Claude).

## Target Users
- Product managers reviewing customer sentiment trends
- Support leads monitoring feedback quality
- Data engineers validating incoming feedback data

## Key Features
1. **Data Validation** — automated quality checks on structured (CSV) and unstructured (text) feedback
2. **Multi-Modal Processing** — text sentiment (Comprehend), image text extraction (Textract), audio transcription (Transcribe), survey summarization
3. **FM-Powered Analysis** — Claude via Bedrock for deep insights, theme extraction, and summarization
4. **Quality Enhancement** — entity extraction, text normalization, feedback loop for continuous improvement
5. **Web Dashboard** — React app for uploading feedback and viewing analysis results

## POC Scope
- Single-region deployment
- Admin-created users via Cognito (no self-signup)
- Sample data included for immediate demo after deploy
- Fully reproducible via `cdk deploy --all`
