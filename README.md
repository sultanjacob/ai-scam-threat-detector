# Explainable AI Scam & Phishing Threat Intelligence Assistant

An end-to-end Cybersecurity & Trust/Safety Natural Language Processing (NLP) portfolio project exploring phishing/smishing detection, behavioural feature engineering, transformer fine-tuning, zero-shot psychological tactic profiling, URL & domain lexical forensics, and Explainable AI (XAI) web deployment.

## Project Architecture & Progression

This repository is structured into five sequential, self-contained notebooks demonstrating a layered, multi-modal defense pipeline against online fraud:

Milestone	Notebook	Core NLP & Security Task	Models & Tools	Key Findings

**Step 1**

	01_scam_linguistic_eda_baseline.ipynb	Linguistic EDA, behavioural feature engineering & hybrid baseline	TF-IDF, Logistic Regression, ColumnTransformer, scikit-learn	Deduplicated 18,634 emails to 17,515 unique records; achieved 97.97% accuracy (0.9982 ROC-AUC) by combining n-grams with 6 engineered behavioural signals (urgency words, currency symbols, exclamation density).

**Step 2**

	02_finetuned_deberta_scam_classifier.ipynb	Contextual transformer fine-tuning & adversarial red-teaming	roberta-base, PyTorch, Hugging Face Trainer	Fine-tuned RoBERTa-base on GPU—pushing accuracy to 99.00% (0.9992 ROC-AUC), cutting both False Positives (22 ➔ 11) and False Negatives (49 ➔ 24) by 50%, and catching typosquatted brand spoofs ("PayPa1").

**Step 3**

	03_scam_tactic_entity_extractor.ipynb	Zero-shot social-engineering tactic profiling & IOC extraction	facebook/bart-large-mnli, dslim/bert-base-NER, Regex	Classified psychological levers (Urgency, Financial Lure, Authority Impersonation, Credential Harvesting) without labelled tactic data, extracted URLs/brands/money demands, and exposed legacy Bayesian "word-salad" spam evasion.

**Step 4**

	04_explainable_scam_copilot_app.ipynb	Multi-model XAI Scam Co-Pilot & interactive web app	BART-MNLI, BERT-NER, Qwen/Qwen2.5-3B-Instruct, Gradio	Deployed a live Gradio web interface (share=True) combining automated IOC telemetry with Qwen2.5-3B plain-English risk verdicts and actionable user safety guidance.

**Step 5**

	05_url_domain_forensics.ipynb	URL & domain lexical forensics engine	tldextract, rapidfuzz, Shannon Entropy, Regex	Built a sub-millisecond domain forensics scorer (0–100) detecting combosquatting (hsbc-uk-cancel-auth.com), leetspeak typosquatting (paypa1-secure-billing.com), high-risk TLDs (.info, .xyz), and DGA randomness while whitelisting official domains (0 false positives).

## Project Architecture & ProgressionExport to Sheets

Head-to-Head Detection Benchmark (Step 1 vs. Step 2)

Evaluated on the identical 3,503-email held-out test set (2,195 Safe Emails, 1,308 Phishing Emails):

Metric	Step 1: Hybrid TF-IDF + Behavioural	Step 2: Fine-Tuned RoBERTa-base	Improvement
Overall Accuracy
	97.97%	99.00%	+1.03%
ROC-AUC Score
	0.9982	0.9992	+0.0010
Macro F1-Score
	0.98	0.99	+0.01
False Positives (Safe Flagged)
	22	11	-50% Error
False Negatives (Scams Missed)
	49	24	-51% Error

Head-to-Head Detection Benchmark (Step 1 vs. Step 2)Export to Sheets

## Tech Stack

• Data & Classical ML: Python, Pandas, NumPy, Hugging Face datasets, scikit-learn, Seaborn
• Deep Learning & LLMs: PyTorch, Hugging Face Transformers, RoBERTa-base, BART-large-MNLI, BERT-base-NER, Qwen2.5-3B-Instruct
• Cybersecurity Forensics & Deployment: tldextract, rapidfuzz, Gradio

## Disclaimer

I developed this project for educational, cybersecurity research, and NLP portfolio demonstration purposes using public phishing datasets (zefang-liu/phishing-email-dataset). Always verify suspicious messages through official channels.
