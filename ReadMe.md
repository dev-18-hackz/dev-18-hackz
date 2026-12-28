<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Tushar Mandal. AI/ML Engineering, Deep Learning, Generative AI. Data Analyst (AI/ML).">
</picture>
</p>

Building, evaluating, and understanding intelligent systems through practical engineering and research-driven experimentation.

**[GitHub](https://github.com/dev-18-hackz/)** | **[LinkedIn](https://www.linkedin.com/in/enthu-tushar-mandal/)** | **[Email](mailto:tushar18mandal004@gmail.com)**

## About

I'm Tushar, a data analyst (AI/ML) with a computer science engineering background, specialized in artificial intelligence and machine learning. I build practical AI systems and then test where they break: which answers are wrong, which evidence was missed, and whether a good score means what it seems to mean.

My main interests are retrieval-augmented generation, deep learning, audio intelligence and model evaluation. I value experiments that can be repeated, claims that come with evidence, and limits written down next to the results.

## Featured project: OpsMind AI

**Policy question-answering with verifiable sources, built to be measured honestly.**

Security-aware RAG, LLM evaluation, AI engineering<br>
[Repository](https://github.com/dev-18-hackz/opsMind_AI) | [Project page](https://dev-18-hackz.github.io/opsMind_AI/) | [Security record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/security/2026-12-09-egress-guard.md) | [Self-audit](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-09-stage1-audit.md)

OpsMind answers employee questions about leave, expenses, travel, security and gifts. It finds the relevant policy passages, shows them, and asks a language model to answer from those passages only. A sentence whose wording matches a passage is linked to that passage. When the documents do not cover a question, the model is instructed to refuse, and the benchmark checks that it does.

The goal is a system whose accuracy can be measured and whose experiments can be repeated. Today it is a command-line tool running on synthetic documents.

### How it works

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/opsmind-pipeline-mobile.svg">
  <img src="assets/opsmind-pipeline.svg" width="100%" alt="OpsMind pipeline. Indexing: policy documents, metadata check, split by section, MiniLM embeddings, ChromaDB index. Answering: question, search for the top 3 passages, show passages, layer 1 provenance check, saved answer lookup, layer 2 payload check, answer model, citations by word overlap, NLI check, answer or refusal. A saved answer skips layer 2 and the model. Layers 1 and 2 run only when the model is outside this machine.">
</picture>
</p>

**Figure 1.** OpsMind in execution order, traced through the source code.

- **Citations come from word overlap, not from the model.** On 150 hand-labeled sentences, this rule named the right passage for 124 of the 131 supported ones, a wrong passage for none, and left 7 uncited. A citation shows where the wording comes from. It does not prove the reasoning is right.
- **Old policy versions stay out of the index** unless they are asked for, so a superseded rule is not presented as today's.
- **Decoding is fixed** at temperature 0 and seed 0 for local and hosted models. Hosted answers still vary a little between runs.

### Keeping private text away from hosted models

A self-audit found that private text could reach a hosted model when the settings and the index disagreed. A failing test captured the leaked request first, and the fix followed. Two independent layers now guard the boundary.

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/opsmind-guard-mobile.svg">
  <img src="assets/opsmind-guard.svg" width="100%" alt="Two-layer egress guard. Layer 1 runs before the answer cache and the model, and re-checks each retrieved passage against its source file: classification, document version, SHA-256 and exact text. Layer 2 runs inside the model client just before the HTTP request, and blocks any shared run of 8 words with a passage that is not cleared. Only then does the request leave the machine.">
</picture>
</p>

**Figure 2.** What has to hold before a passage leaves the machine.

To check that the tests would notice a broken guard, each layer was switched off on purpose:

| Switched off | Security tests that fail, of 26 |
| --- | ---: |
| Nothing | 0 |
| Layer 1 | 7 |
| Layer 2 | 4 |
| Both | 19 |

This is a control built from a reproduced failure and covered by tests. It is not a certified security product. The [security record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/security/2026-12-09-egress-guard.md) lists the threat model, what is out of scope, and the original run on 25 tests.

### Benchmark results

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/opsmind-results-mobile.svg">
  <img src="assets/opsmind-results.svg" width="100%" alt="Questions passed out of 61. Qwen 2.5 1.5B on Ollama, CPU: 35 to 37 (development 23 to 25 of 37, validation 12 of 24). Qwen 2.5 3B on Ollama, CPU: 51 to 52 (development 35, validation 16 to 17). Qwen 3.8 27B on Groq, hosted: 58 (development 37, validation 21).">
</picture>
</p>

> [!IMPORTANT]
> These results come from a small benchmark built on synthetic documents written for this project. They are not production accuracy and do not establish performance on real company documents. Validation questions were also used during development, so this is not an untouched test set. The grader uses word-pattern matching and only detects errors it was designed to identify. Differences of one or two questions are within run-to-run noise.

**Figure 3.** Benchmark scores with version 2 of the grader.

The 61 questions cover 6 policy documents. Ten must be refused. Others test superseded versions, false premises, and answers that need more than one document. The reference evidence for a question gives the exact quote, document ID, version and section.

### What failed, and what changed

- **The first grader was too lenient.** A content-free reply such as "No, that is not allowed." passed 6 of the 51 answerable questions. Version 2 passes none of them. Saved answers were scored again without calling a model, and no run lost more than one question. [Record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-09-stricter-grading.md)
- **The sentence checker was not reliable enough.** A DeBERTa-v3 NLI model was tested against 150 hand-labeled sentences. It caught only 25–42% of the problem sentences, and only 25–43% of its warnings were right. Its warnings are now off by default, and its verdicts are still recorded so a better version can be compared. [Record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-21-sentence-check.md)
- **The held-out questions did not stay held out.** They were read during development, so they were renamed "validation". A new, sealed test set is planned. [Audit](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-09-stage1-audit.md)

<details>
<summary><b>What every evaluation run records</b></summary>

<br>

- The full Git commit, plus the diff of any uncommitted changes
- Hashes of the question set and of the grading code
- A fingerprint of the index and the documents in it
- The system prompt and its hash
- The model, its settings, and the model digest for Ollama
- Installed library versions, and any that differ from the lock file

API keys are left out, and a test checks that.

</details>

The project has 362 fast tests, exact dependency pins with a test that fails when versions drift, and Ruff checks. GitHub Actions runs them on pushes to main and on pull requests.

**Built with** Python, ChromaDB, Sentence Transformers, Ollama, Groq, DeBERTa-v3, SQLite, pytest, Ruff and GitHub Actions.

## Featured project: MC-SEA

**Exploring training-free speaker anonymization through controlled transformations of speaker embeddings.**

Audio intelligence, speaker privacy, research<br>
[Repository](https://github.com/dev-18-hackz/Audio-Anonymization)

MC-SEA (Margin-Controlled Speaker Embedding Anonymizer) replaces a speaker's embedding with one taken from a pool of other speakers. Nothing is trained. The method searches the pool for a substitute that is far from the original voice and still keeps the relations between speakers in the same conversation. The research question is how far those two aims can be met at once.

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/mcsea-pipeline-mobile.svg">
  <img src="assets/mcsea-pipeline.svg" width="100%" alt="MC-SEA pipeline. Speaker separation, described in the repository but without published code: speech, voice activity detection with Silero, ECAPA-TDNN embeddings, spectral clustering. Substitution and evaluation, in the published notebooks: one track per speaker, a 192-value ECAPA-TDNN embedding, margin-controlled substitution from a pool of 40 LibriSpeech test-clean speakers, the substituted embedding, and cosine similarity to the original.">
</picture>
</p>

**Figure 4.** The MC-SEA pipeline. Dashed steps are described in the repository, but their code is not published there.

For original embeddings $x_i$ and substitutes $a_i$, the search minimizes:

```math
\begin{aligned}
L ={} & \sum_i \cos(x_i, a_i) \\
 & + \sum_{i<j} \bigl|\cos(a_i, a_j) - \cos(x_i, x_j)\bigr| \\
 & + \lambda \sum_i \max\bigl(0,\ \cos(x_i, a_i) - m\bigr)^2
\end{aligned}
```

The first two terms are the ADS baseline as implemented in the notebooks. MC-SEA adds the third, with margin m = −0.2 and λ = 1.

| Saved run | ADS baseline | MC-SEA |
| --- | ---: | ---: |
| Conversations: 100 speaker tracks | −0.056 ± 0.053 | −0.057 ± 0.053 |
| LibriSpeech dev-clean: 120 utterances, 40 speakers | −0.075 ± 0.046 | −0.075 ± 0.046 |

Mean cosine similarity to the original embedding, ± standard deviation. Lower means further from the original voice.

**Where it stands:** the two methods are level on both runs, so the margin term has not shown a benefit yet. With one speaker per item, as in the second run, both losses always pick the same substitute. The output is an embedding, not anonymized audio. The repository does not test re-identification attacks or speech quality, so these numbers are not a privacy guarantee.

**Built with** Python, PyTorch, torchaudio, SpeechBrain, scikit-learn, pandas and NumPy, on CUDA.

## Research in progress / Currently building

| Project | Status |
| --- | --- |
| MeetFlow AI | In progress, private repository |
| Failover Controller | In progress, private repository |
| DeepFake Detection | In progress, private repository |

## Research and experiments

- **LLM evaluation.** Benchmark design, a grader tested against deliberately wrong answers, and saved runs that can be scored again when the grader changes. [Evaluation guide](https://github.com/dev-18-hackz/opsMind_AI/blob/main/evals/README.md)
- **Generative AI.** Retrieval-augmented generation with source attribution. Five citation rules were compared on hand-labeled sentences, and local and hosted models on the same questions. [Citation comparison](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-21-sentence-check.md)
- **Audio intelligence.** Speaker embeddings and speaker anonymization. Flipping an embedding's sign scores a cosine of −1.0 and is trivial to undo, so cosine similarity alone cannot show privacy. [Notebook](https://github.com/dev-18-hackz/Audio-Anonymization/blob/main/MSA%20Ours.ipynb)
- **Engineering reliability.** Tests, pinned dependencies, run provenance and automated checks. [CI workflow](https://github.com/dev-18-hackz/opsMind_AI/blob/main/.github/workflows/ci.yml)

## Tech stack

| Area | Tools |
| --- | --- |
| **Programming** | <img src="assets/badges/python.svg" alt="Python"> <img src="assets/badges/sql.svg" alt="SQL"> <img src="assets/badges/c.svg" alt="C"> <img src="assets/badges/cpp.svg" alt="C++"> <img src="assets/badges/java.svg" alt="Java"> |
| **Machine learning** | <img src="assets/badges/pytorch.svg" alt="PyTorch"> <img src="assets/badges/tensorflow.svg" alt="TensorFlow"> <img src="assets/badges/scikit-learn.svg" alt="scikit-learn"> |
| **Data science** | <img src="assets/badges/numpy.svg" alt="NumPy"> <img src="assets/badges/pandas.svg" alt="pandas"> <img src="assets/badges/matplotlib.svg" alt="Matplotlib"> <img src="assets/badges/scipy.svg" alt="SciPy"> <img src="assets/badges/plotly.svg" alt="Plotly"> |
| **Generative AI** | <img src="assets/badges/chromadb.svg" alt="ChromaDB"> <img src="assets/badges/ollama.svg" alt="Ollama"> <img src="assets/badges/sentence-transformers.svg" alt="Sentence Transformers"> |
| **Engineering** | <img src="assets/badges/git.svg" alt="Git"> <img src="assets/badges/github-actions.svg" alt="GitHub Actions"> <img src="assets/badges/docker.svg" alt="Docker"> <img src="assets/badges/fastapi.svg" alt="FastAPI"> <img src="assets/badges/mlflow.svg" alt="MLflow"> |
| **Vision and compute** | <img src="assets/badges/opencv.svg" alt="OpenCV"> <img src="assets/badges/cuda.svg" alt="CUDA"> <img src="assets/badges/google-cloud.svg" alt="Google Cloud"> |
| **Visualization** | <img src="assets/badges/power-bi.svg" alt="Power BI"> |

Bright badges are used in my public code: [OpsMind](https://github.com/dev-18-hackz/opsMind_AI), [MC-SEA](https://github.com/dev-18-hackz/Audio-Anonymization), [Helmet Detection](https://github.com/dev-18-hackz/Helmet-Detection) and a [Flask shop](https://github.com/dev-18-hackz/FullStack_Ecommerce_Website). Grey badges are tools I work with that those repositories do not show.

## Contributions

<p>
<picture>
  <source media="(max-width: 640px)" srcset="assets/contributions-mobile.svg">
  <img src="assets/contributions.svg" width="100%" alt="Calendar of public GitHub contributions over the last year. The live version is on the profile page.">
</picture>
</p>

## Contact

[LinkedIn](https://www.linkedin.com/in/enthu-tushar-mandal/) | [tushar18mandal004@gmail.com](mailto:tushar18mandal004@gmail.com) | [GitHub](https://github.com/dev-18-hackz/) | [Instagram](https://instagram.com/tushar_18_mandal)
