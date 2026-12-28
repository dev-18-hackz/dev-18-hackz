<div align="center">

# TUSHAR MANDAL

### AI/ML ENGINEERING · DEEP LEARNING · GENERATIVE AI

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&pause=1200&color=A78BFA&center=true&vCenter=true&width=650&lines=Building+evidence-grounded+AI+systems;Exploring+deep+learning+and+audio+intelligence;Evaluating+models%2C+not+just+demonstrating+them)](https://git.io/typing-svg)

Building, evaluating, and understanding intelligent systems through practical engineering and research-driven experimentation.

[GitHub](https://github.com/dev-18-hackz) · [LinkedIn](https://www.linkedin.com/in/enthu-tushar-mandal/) · [Email](mailto:tushar18mandal004@gmail.com)

</div>

---

## About

I'm Tushar, a Computer Science Engineer specializing in Artificial Intelligence and Machine Learning, currently working as a Data Analyst (AI/ML).

My interests sit at the intersection of **machine learning engineering, generative AI, audio intelligence, and model evaluation**. I enjoy building systems, investigating where they fail, and making experiments reproducible—not just presenting a successful demo.

I value evidence-backed claims, clear engineering decisions, and honest reporting of limitations.

## Featured work

### 01 · OpsMind AI

**Policy question-answering with verifiable sources, built to be measured honestly.**

[Repository](https://github.com/dev-18-hackz/opsMind_AI)

OpsMind answers employee questions about company policies covering leave, expenses, travel, security, and gifts. It retrieves relevant policy passages, generates an evidence-grounded response, and links each answer sentence to its supporting passage. If the documents do not support an answer, the system refuses.

The project is designed around a central engineering question: **can the system's answers be evaluated, traced to evidence, and reproduced?**

#### System architecture

```mermaid
flowchart TD
    A[Policy documents] --> B[Classification and source hashing]
    B --> C[MiniLM embeddings]
    C --> D[(Persistent ChromaDB index)]
    E[Employee question] --> F[Semantic retrieval]
    D --> F
    F --> G[Layer 1: passage clearance and source integrity]
    G --> H[Answer generation]
    H --> I[Layer 2: hosted-model egress guard]
    I --> J[Sentence-level evidence attribution]
    J --> K[Grounded answer or refusal]
```

#### Engineering highlights

| Area | Implementation |
|---|---|
| Retrieval | Sentence-transformer embeddings using a pinned MiniLM revision; persistent ChromaDB index |
| Policy versioning | Superseded policy versions are excluded from the index by default |
| Generation | Local Ollama models (Qwen 2.5 1.5B / 3B) and hosted OpenAI-compatible inference (Qwen 3.8 27B through Groq) |
| Evidence | Sentence-level citations linking generated claims to supporting passages |
| Security | Two-layer egress guard with document classification and source-file integrity checks |
| Reproducibility | Commit, applicable diff, question-set and grader hashes, index fingerprint, model digests, prompt, and settings recorded per run |
| Quality checks | Dependency lock, version-drift test, Ruff, and 362 fast tests in GitHub Actions |

#### Security: two independent checks

- **Layer 1 — before cache/model use:** each retrieved passage is checked against its source file. The system refuses if the passage is not cleared or the source file has changed.
- **Layer 2 — at the generator boundary:** hosted/remote model generators block requests that overlap with uncleared passage text. Unclassified documents are not sent to external models.

The guard was strengthened after an audit reproduced a private-text egress path. Mutation testing then checked that disabling either layer causes its corresponding tests to fail.

#### Evaluation

The versioned benchmark contains **61 questions across 6 synthetic policy documents**, including 10 required refusals, version traps, false premises, and questions requiring evidence from multiple documents. Answerable questions have reference evidence tied to an exact quote, document, version, and section.

| Answer model | Execution | Passed with grader v2 |
|---|---|---:|
| Qwen 2.5 1.5B | Ollama · CPU | 35–37 / 61 |
| Qwen 2.5 3B | Ollama · CPU | 51–52 / 61 |
| Qwen 3.8 27B | Groq · hosted | 58 / 61 |

> **Benchmark limitations:** These results come from a small benchmark built on synthetic documents for this project. They are not production accuracy and do not establish performance on real company policies. Validation questions were also used during development, so this is not an untouched test set. The grader uses word-pattern matching and only catches error types it was designed to detect. Differences of one or two questions are within run-to-run noise.

#### Experiments and lessons

- The initial grader allowed answers with no meaningful content to pass six questions. Grader v2 was hardened, and saved answers were rescored without rerunning model inference.
- A DeBERTa-v3 NLI sentence checker was compared against hand-labelled examples. It missed many problematic sentences and produced frequent false alarms, so its warnings are disabled by default.
- Citation matching was tested on 150 hand-labelled sentences; the selected method most often identified the correct supporting passage. A citation indicates evidence provenance, not proof that the claim is true.

<details>
<summary><strong>Reproducibility details</strong></summary>

Each evaluation run records:
- Full Git commit and applicable diff for uncommitted changes.
- Question-set and grader hashes.
- Index fingerprint.
- Prompt, model digests, and inference settings.
- No API keys or credentials.

The repository includes a dependency lock file and a test that detects installed-version drift. Ruff and 362 fast tests run through GitHub Actions on pushes and pull requests.

</details>

**Stack:** Python · ChromaDB · Sentence Transformers · Ollama · Groq · DeBERTa-v3 · Ruff · GitHub Actions

---

### 02 · Audio Anonymization — MC-SEA

**Exploring training-free speaker anonymization through controlled speaker-embedding transformations.**

[Repository](https://github.com/dev-18-hackz/Audio-Anonymization)

MC-SEA investigates speaker privacy by modifying speaker embeddings rather than training a separate anonymization model.

**Core approach**
- ECAPA-TDNN speaker embeddings.
- Spectral clustering.
- Margin-controlled embedding substitution.
- Cosine-similarity-based privacy evaluation.

```mermaid
flowchart LR
    A[Audio input] --> B[ECAPA-TDNN]
    B --> C[Speaker embeddings]
    C --> D[Spectral clustering]
    D --> E[Margin-controlled substitution]
    E --> F[Anonymized embedding]
    F --> G[Privacy and utility evaluation]
```

The project explores the privacy–utility trade-off in speaker representation. It should not be interpreted as a guarantee of complete identity removal.

**Focus:** Speaker embeddings · Audio processing · Clustering · Privacy evaluation

---

## Research & experiments

- **Retrieval-augmented generation:** evidence retrieval, source attribution, refusal behaviour, and evaluation.
- **LLM evaluation:** benchmark design, grader validation, reproducibility, and failure analysis.
- **Audio intelligence:** speaker anonymization, audio deepfake detection, and signal-processing approaches.
- **Deep learning:** model behaviour, generalization, and practical evaluation.
- **Engineering reliability:** testing, versioned experiments, dependency control, and CI.

## Currently building

A few projects are in progress or maintained in private repositories. Their implementation details are intentionally not presented as completed work.

| Project | Status |
|---|---|
| MeetFlow AI | In progress · Private repository |
| Failover Controller | In progress · Private repository |
| DeepFake Detection | Private repository |

## Technical toolkit

**Programming**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Machine learning & data**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)

**Generative AI & engineering**  
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6D4AFF?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Computer vision, cloud & analytics**  
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

---

## Connect

I'm interested in practical AI/ML engineering, research-oriented projects, and thoughtful open-source collaboration.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dev-18-hackz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enthu-tushar-mandal/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tushar18mandal004@gmail.com)

---

<div align="center">
<sub>Evidence over hype. Reproducibility over screenshots. Engineering over buzzwords.</sub>
</div>
