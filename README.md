<div align="center">
  <img src="assets/hero.svg" alt="Tushar Mandal — AI/ML Engineering portfolio" width="100%" />
  <br/>
  <a href="https://github.com/dev-18-hackz"><img src="https://img.shields.io/badge/GitHub-dev--18--hackz-171321?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/enthu-tushar-mandal/"><img src="https://img.shields.io/badge/LinkedIn-Connect-6D5DFB?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:tushar18mandal004@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-8B5CF6?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>

<div align="center">

**AI/ML ENGINEERING** &nbsp;·&nbsp; **DEEP LEARNING** &nbsp;·&nbsp; **GENERATIVE AI**

*I build AI systems, test their behaviour, and investigate what the results actually prove.*

</div>

---

## ◈ About

I'm Tushar — a Computer Science Engineer specializing in AI & Machine Learning, currently working as a **Data Analyst (AI/ML)**.

My interests include retrieval-augmented generation, deep learning, audio intelligence, and model evaluation. I care about the engineering behind a result: what evidence supports it, where the system fails, whether the experiment can be repeated, and what limitations should be reported.

## ◈ Selected projects

<table>
<tr>
<td width="50%" valign="top">
<h3>01 / OpsMind AI</h3>
<strong>Evidence-grounded policy QA · Security-aware RAG</strong>
<p>A policy assistant that retrieves relevant passages, links answer sentences to evidence, and refuses unsupported questions.</p>
<img src="https://img.shields.io/badge/RAG-ChromaDB-8B5CF6?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM-Evaluation-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/Security-Egress%20Guard-6D5DFB?style=flat-square"/>
<p><a href="https://github.com/dev-18-hackz/opsMind_AI"><strong>Explore repository ↗</strong></a></p>
</td>
<td width="50%" valign="top">
<h3>02 / MC-SEA Audio Anonymization</h3>
<strong>Speaker privacy · Audio intelligence</strong>
<p>Research-oriented exploration of training-free speaker anonymization using controlled speaker-embedding transformations.</p>
<img src="https://img.shields.io/badge/ECAPA--TDNN-Audio-8B5CF6?style=flat-square"/>
<img src="https://img.shields.io/badge/Spectral-Clustering-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/Privacy--Utility-Study-6D5DFB?style=flat-square"/>
<p><a href="https://github.com/dev-18-hackz/Audio-Anonymization"><strong>Explore repository ↗</strong></a></p>
</td>
</tr>
</table>

---

## ◈ 01 — OpsMind AI

<div align="center">
<img src="assets/opsMind-architecture.svg" width="100%" alt="OpsMind AI architecture diagram"/>
<sub>Conceptual system view · implementation details are documented in the repository</sub>
</div>

**Policy question-answering with verifiable sources, built to be measured honestly.**

OpsMind answers employee questions about leave, expenses, travel, security, and gifts. It retrieves policy passages, generates an answer grounded in those passages, and links each answer sentence to its supporting evidence. When the documents do not support an answer, it refuses.

### What makes the project interesting

| Component | Design |
|:--|:--|
| Retrieval | Sentence-transformer embeddings using a pinned MiniLM revision and persistent ChromaDB |
| Policy versions | Superseded policy versions excluded from the index by default |
| Generation | Qwen 2.5 1.5B / 3B locally through Ollama; Qwen 3.8 27B through Groq |
| Evidence | Sentence-level citations to supporting policy passages |
| Provenance | Commit, applicable diff, question/grader hashes, index fingerprint, model digests, prompt and settings recorded per run |
| CI | Dependency lock and drift test; Ruff and 362 fast tests through GitHub Actions |

### Two-layer egress protection

- **Layer 1 — retrieval boundary:** rechecks each retrieved passage against its source file and classification before cache/model use; refuses uncleared or changed source material.
- **Layer 2 — generator boundary:** hosted/remote generators block requests that overlap with uncleared passage text. Unclassified documents are not sent to external models.

An audit reproduced a private-text egress path before the guard was fixed. Mutation testing checked that disabling either layer causes its corresponding tests to fail.

### Evaluation snapshot

A versioned benchmark of **61 questions across 6 synthetic policy documents**, including 10 required refusals, version traps, false premises, and multi-document questions.

<table>
<tr><th>Model</th><th>Runtime</th><th>Passed · grader v2</th></tr>
<tr><td>Qwen 2.5 1.5B</td><td>Ollama / CPU</td><td><strong>35–37 / 61</strong></td></tr>
<tr><td>Qwen 2.5 3B</td><td>Ollama / CPU</td><td><strong>51–52 / 61</strong></td></tr>
<tr><td>Qwen 3.8 27B</td><td>Groq / hosted</td><td><strong>58 / 61</strong></td></tr>
</table>

> **Read the results carefully.** This is a small benchmark built on synthetic documents written for this project—not production accuracy or evidence of performance on real company policies. Validation questions were also used during development, so this is not an untouched test set. The grader uses word-pattern matching and detects only the error types it was designed for. Differences of one or two questions are within run-to-run noise.

<details>
<summary><strong>Experiments, failure analysis & reproducibility</strong></summary>

- The first grader was too lenient: answers with no meaningful content passed six questions. Grader v2 was hardened, then saved answers were rescored without rerunning inference.
- A DeBERTa-v3 NLI sentence checker was evaluated against hand-labelled examples. It missed many problematic sentences and produced frequent false alarms; warnings are therefore disabled by default.
- Citation matching was evaluated on 150 hand-labelled sentences. The selected method most often identified the correct supporting passage. A citation establishes provenance, not truth.
- Runs record the full Git commit, applicable uncommitted diff, question-set and grader hashes, index fingerprint, prompt, model digests, and inference settings. API keys are excluded.
- Prompts/settings are tuned on development questions only, and runs are repeated before differences are trusted.

</details>

<a href="https://github.com/dev-18-hackz/opsMind_AI"><strong>View OpsMind AI source code ↗</strong></a>

---

## ◈ 02 — Audio anonymization / MC-SEA

**Exploring training-free speaker anonymization through controlled transformations of speaker embeddings.**

The project investigates speaker privacy by modifying speaker embeddings rather than training a separate anonymization model.

- ECAPA-TDNN speaker embeddings
- Spectral clustering
- Margin-controlled embedding substitution
- Cosine-similarity-based privacy evaluation

The research question is the **privacy–utility trade-off** in speaker representations. This is not a claim of guaranteed or complete identity removal.

<a href="https://github.com/dev-18-hackz/Audio-Anonymization"><strong>View Audio Anonymization repository ↗</strong></a>

---

## ◈ Research directions

<table>
<tr>
<td><strong>GENAI & RAG</strong><br/><sub>Evidence retrieval · Grounded generation · Refusal behaviour · Source attribution</sub></td>
<td><strong>MODEL EVALUATION</strong><br/><sub>Benchmark design · Grader validation · Failure analysis · Reproducibility</sub></td>
</tr>
<tr>
<td><strong>AUDIO INTELLIGENCE</strong><br/><sub>Speaker anonymization · Audio deepfake detection · Signal processing</sub></td>
<td><strong>RELIABLE ML</strong><br/><sub>Testing · Versioned experiments · Dependency control · CI</sub></td>
</tr>
</table>

## ◈ In the lab

<sub>Private repositories / work in progress — not presented as completed or publicly available products.</sub>

| Project | Status |
|:--|:--|
| MeetFlow AI | In progress · Private |
| Failover Controller | In progress · Private |
| DeepFake Detection | Private |

## ◈ Technology

<div align="center">

**LANGUAGES**

<img src="https://skillicons.dev/icons?i=python,cpp,c,java,mysql&theme=dark" alt="Python, C++, C, Java and MySQL"/>

**AI / ML & DATA**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv,sklearn&theme=dark" alt="PyTorch, TensorFlow, OpenCV and scikit-learn"/>

**TOOLS & ENGINEERING**

<img src="https://skillicons.dev/icons?i=docker,fastapi,git,github,githubactions,gcp&theme=dark" alt="Docker, FastAPI, Git, GitHub, GitHub Actions and Google Cloud"/>

</div>

<p align="center">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/ChromaDB-6D5DFB?style=flat-square"/>
<img src="https://img.shields.io/badge/Ollama-111111?style=flat-square&logo=ollama&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
</p>

---

## ◈ GitHub activity

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=dev-18-hackz&bg_color=0d1117&color=c4b5fd&line=8b5cf6&point=67e8f9&area=true&area_color=6d28d9&hide_border=true" width="100%" alt="GitHub contribution activity graph"/>
</div>
<sub>Third-party activity visualization; may occasionally be unavailable. GitHub's native contribution calendar remains the source of record.</sub>

---

<div align="center">

### Let's build something worth measuring.

Open to thoughtful AI/ML engineering collaborations and research-driven projects.

[GitHub](https://github.com/dev-18-hackz) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/enthu-tushar-mandal/) &nbsp;·&nbsp; [Email](mailto:tushar18mandal004@gmail.com)

<sub>Evidence over hype · Reproducibility over screenshots · Engineering over buzzwords</sub>

</div>
