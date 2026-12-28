<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="824" alt="Tushar Mandal. AI/ML engineering, deep learning, generative AI. Building, evaluating, and understanding intelligent systems through practical engineering and research-driven experimentation.">
</picture>
</p>

<p align="center">
<a href="https://github.com/dev-18-hackz"><img src="assets/link-github.svg" height="36" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/enthu-tushar-mandal/"><img src="assets/link-linkedin.svg" height="36" alt="LinkedIn"></a>
<a href="mailto:tushar18mandal004@gmail.com"><img src="assets/link-email.svg" height="36" alt="Email"></a>
<a href="https://instagram.com/tushar_18_mandal"><img src="assets/link-instagram.svg" height="36" alt="Instagram"></a>
</p>

<p align="center">
<img src="assets/about.svg" width="410" alt="About me. I'm Tushar, a computer science engineer specializing in artificial intelligence and machine learning, working as a Data Analyst (AI/ML). I build AI systems, then investigate them: how they retrieve evidence, where they fail, what they could leak, and whether a result still holds when the experiment is run again. My interests are retrieval-augmented generation, deep learning, audio intelligence and model evaluation.">
<img src="assets/stack.svg" width="410" alt="Tech stack. Used in the public repositories below: Python, SQL, PyTorch, scikit-learn, NumPy, Pandas, ChromaDB, Ollama, RAG, Git, GitHub Actions, CUDA. Also: C, C++, Java, TensorFlow, SciPy, Matplotlib, Plotly, LangChain, Docker, FastAPI, MLflow, OpenCV, Google Cloud, Power BI.">
</p>

## Featured projects

<p align="center">
<a href="https://github.com/dev-18-hackz/opsMind_AI"><img src="assets/card-opsmind.svg" width="410" alt="OpsMind AI: security-aware RAG and LLM evaluation. Policy question-answering with verifiable sources, built to be measured honestly. View repository."></a>
<a href="https://github.com/dev-18-hackz/Audio-Anonymization"><img src="assets/card-audio.svg" width="410" alt="Audio Anonymization (MC-SEA): speaker privacy research. Exploring training-free speaker anonymization through controlled changes to speaker embeddings. View repository."></a>
</p>

## OpsMind AI

OpsMind answers employee questions about company policies on leave, expenses, travel, security and gifts. It retrieves the relevant passages, asks a model to answer from those passages only, and links each supported sentence to the passage behind it. When the policies do not cover a question, it is designed to refuse.

The goal is a system whose accuracy can be measured and whose experiments can be repeated, not a polished chatbot demo.

[Repository](https://github.com/dev-18-hackz/opsMind_AI) &nbsp;|&nbsp; [Project page](https://dev-18-hackz.github.io/opsMind_AI/)

<p align="center">
<img src="assets/opsmind-index.svg" width="410" alt="Building the index: policy documents, validate classification and leave out superseded versions, split by section with classification and source hash on each chunk, embed with pinned MiniLM-L6-v2, store in a persistent ChromaDB index. Every evaluation run records the Git commit and diff, question-set and grader hashes, index fingerprint, system prompt, model digest, settings and library versions, and never API keys.">
<img src="assets/opsmind-answer.svg" width="410" alt="Answering a question: retrieve the top 3 passages, Layer 1 provenance check, answer cache, Layer 2 payload guard, answer model, attach citations, then a cited answer or a refusal. Both guard layers run before the model. Either can refuse. A local model skips both because nothing leaves the machine.">
</p>

### Keeping private text away from hosted models

Two independent checks stand between a policy document and a model on someone else's server. If either one fails, the request is refused.

| | Layer 1: provenance check | Layer 2: payload guard |
|---|---|---|
| **Runs** | After retrieval, before the cache and the model | Inside the hosted or remote generator, just before the request is sent |
| **Checks** | The passage is cleared, and its source file still has the same ID, version, SHA-256, classification and text | The outgoing text shares no run of 8 words with any passage that is not cleared |
| **Known limit** | Trusts the classification in the document's metadata file | Catches copied text, not a paraphrase |

This design came from a failure. A self-audit found that private text could reach the hosted model when the index and the settings disagreed. A failing test captured the outgoing request and reproduced the leak, and only then was the guard rewritten. No real company document had been indexed.

Switching a layer off makes its tests fail: 7 of 26 security tests without Layer 1, 3 without Layer 2, and 19 without both. That shows the tests cover the guard. It is not a security certification. The [decision record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/security/2026-12-09-egress-guard.md) has the threat model and the remaining limits.

### Benchmark results

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/opsmind-results-mobile.svg">
  <img src="assets/opsmind-results.svg" width="824" alt="Questions passed out of 61, grader version 2. Qwen 2.5 1.5B on Ollama, CPU: 35 to 37. Qwen 2.5 3B on Ollama, CPU: 51 to 52. Qwen 3.8 27B hosted on Groq: 58. Small synthetic benchmark, not production accuracy.">
</picture>
</p>

> **Read these numbers with care.** These results come from a small benchmark built on synthetic documents written for this project. They are not production accuracy and do not establish performance on real company documents. Validation questions were also used during development, so this is not an untouched test set. The grader uses word-pattern matching and only detects errors it was designed to identify. Differences of one or two questions are within run-to-run noise.

<details>
<summary><b>How the benchmark works</b></summary>

<br>

- **Questions:** 61 questions over 6 synthetic policy documents. 10 must be refused. The rest include version traps, false premises and questions that need more than one document.
- **Reference evidence:** each of the 51 answerable questions is tied to exact quotes, with document ID, version and section. A test checks that every quote appears in the documents.
- **Decoding:** temperature 0 and seed 0 for every model. Hosted answers still vary slightly between runs.
- **Discipline:** prompts and settings are tuned on the 37 development questions only, and runs are repeated before a difference is trusted.
- **Tests:** 362 fast tests and Ruff checks run in GitHub Actions on pushes to main and on pull requests. One test fails if an installed library drifts from the lock file.

</details>

## Audio Anonymization (MC-SEA)

MC-SEA, the Margin-Controlled Speaker Embedding Anonymizer, asks how far a speaker's identity can be hidden without training a model. It swaps a speaker's embedding for that of another real speaker, chosen from a pool to be unlike the original. In a conversation, it also tries to preserve how the speakers differ from each other.

[Repository](https://github.com/dev-18-hackz/Audio-Anonymization)

<p align="center">
<img src="assets/mcsea-pipeline.svg" width="410" alt="MC-SEA pipeline: speech, voice detection and spectral clustering (described in the README but not in the published notebooks), ECAPA-TDNN embedding, margin-controlled substitution from a pool of 40 speakers, substitute embedding. Evaluated by cosine similarity to the original speaker.">
<img src="assets/mcsea-result.svg" width="410" alt="Mean cosine similarity to the original speaker. Conversations, 100 speakers: ADS -0.056, MC-SEA -0.057. LibriSpeech dev-clean, 120 utterances: ADS -0.075, MC-SEA -0.075. The margin target was -0.20. No measurable gain over the ADS baseline.">
</p>

The result so far is a negative one: the margin penalty does not measurably beat the ADS baseline. When one speaker is processed alone, the penalty cannot change which substitute is chosen, so the two methods tie. With conversations, the difference is far smaller than the spread.

This is research on embeddings, not a privacy guarantee. It does not generate anonymized audio, and it has not yet been tested against re-identification attacks or for how useful the speech remains.

## Experiments, including the ones that failed

- **Does the grader pass bad answers?** It did. Version 1 passed content-free replies such as "No, that is not allowed." on 6 of 51 questions. Version 2 passes none, and saved answers were rescored without calling a model again. [Record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-09-stricter-grading.md)
- **Can an NLI model catch bad sentences?** Not well enough. Against my own labels on 150 answer sentences, DeBERTa-v3 caught 12 of 48 problem sentences and flagged 16 of 100 good ones. Its warnings are off by default. [Record](https://github.com/dev-18-hackz/opsMind_AI/blob/main/docs/audit/2026-12-21-sentence-check.md)
- **How should a sentence get its citation?** Plain word overlap beat four other rules. It found the right passage for 124 of 131 supported sentences and never a wrong one, while the NLI rule got 107 right and 4 wrong. An LLM, not a person, labelled which sentences were supported.
- **Does a margin penalty improve speaker privacy?** Not measurably. MC-SEA and ADS, run on the same embeddings and speaker pool, came out level.

## Research focus and work in progress

<p align="center">
<img src="assets/focus.svg" width="410" alt="Research focus: LLM evaluation (benchmarks, grader validation, failure analysis); retrieval and attribution (evidence, citations, secure inference); audio intelligence (speaker embeddings, speaker privacy); engineering reliability (tests, versioned experiments, CI).">
<img src="assets/building.svg" width="410" alt="Currently building: MeetFlow AI, Failover Controller and DeepFake Detection. All three are in progress, in private repositories, and unfinished.">
</p>

## Contribution activity

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="assets/contributions-mobile.svg">
  <img src="assets/contributions.svg" width="824" alt="GitHub contribution calendar for the last year. The same calendar appears on this profile page.">
</picture>
</p>

## Connect

I'm open to collaboration on AI/ML engineering and research projects.

[GitHub](https://github.com/dev-18-hackz) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/enthu-tushar-mandal/) &nbsp;|&nbsp; [tushar18mandal004@gmail.com](mailto:tushar18mandal004@gmail.com) &nbsp;|&nbsp; [Instagram](https://instagram.com/tushar_18_mandal)
