# MediBridge-Bharat 🏥🇮🇳

**MediBridge-Bharat** is an AI-powered healthcare accessibility tool designed to bridge the language and literacy gap in rural India. It transforms complex medical reports into simplified, spoken vernacular summaries.

## 🚀 Overview
In rural Bharat, patients and ASHA workers often struggle with complex medical jargon and English-only documentation. This project provides a "Scan-to-Speech" pipeline that interprets lab results and prescriptions, simplifying them into 10+ Indian regional languages.

## ✨ Key Features
* **Vernacular First:** Support for Hindi, Tamil, Telugu, Bengali, and more via voice output.
* **Medical Simplification:** Uses LLMs to translate technical jargon into "layman's terms."
* **Offline Mode:** Basic processing capabilities for areas with limited connectivity.
* **Privacy-Centric:** Local data caching and encryption for patient confidentiality.

## 🛠️ Tech Stack
* **AI/LLM:** Amazon Bedrock (Claude-3 Haiku)
* **Backend:** Python & FastAPI
* **Frontend:** Streamlit
* **OCR:** EasyOCR / Tesseract
* **Architected With:** [Kiro](https://kiro.dev/) (Spec-Driven Development)

## 📁 Repository Structure
- `requirements.md`: System requirements and user stories (Generated via Kiro).
- `design.md`: Technical architecture and data flow (Generated via Kiro).
- `app/`: (Future) Source code directory.

## 📜 Mandatory Hackathon Files
- [Requirements Document](./requirements.md)
- [Design Document](./design.md)

---
*Developed as a solo project for the AI for Bharat Hackathon.*
